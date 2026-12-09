--[[ Stumble Dash — Panel ]]
-- Cola no executor com o jogo rodando.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local RS = game:GetService("ReplicatedStorage")
local RF = game:GetService("ReplicatedFirst")

local lp = Players.LocalPlayer
local unpack = table.unpack or unpack

-- evita duplicar
for _, root in ipairs({(gethui and gethui()) or game:GetService("CoreGui"), game:GetService("CoreGui")}) do
    local old = root:FindFirstChild("StumblePanel")
    if old then old:Destroy() end
end

local state = {
    speed = 16,
    jump = 50,
    punch_force = 100,
    punch_mult = 1,
    fly_speed = 60,
    inf_jump = false,
    fly = false,
    noclip = false,
    god = false,
    fullbright = false,
    antiafk = false,
}

---------------------------------------------------------------------
-- Helpers
---------------------------------------------------------------------
local function new(class, props, parent)
    local inst = Instance.new(class)
    for k, v in pairs(props) do
        if k ~= "Parent" then inst[k] = v end
    end
    inst.Parent = parent
    return inst
end

local function get_char()
    return lp.Character
end

local function get_hum()
    local char = get_char()
    return char and char:FindFirstChildOfClass("Humanoid")
end

local function find_remotes(patterns, roots)
    roots = roots or {RS, RF}
    local out = {}
    for _, root in ipairs(roots) do
        for _, obj in ipairs(root:GetDescendants()) do
            if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
                local n = obj.Name:lower()
                for _, p in ipairs(patterns) do
                    if n:find(p, 1, true) then
                        table.insert(out, obj)
                        break
                    end
                end
            end
        end
    end
    return out
end

local punch_remotes = find_remotes({"punch", "hit", "attack", "smack", "slap", "knock", "damage", "force", "power"})
local revive_remotes = find_remotes({"revive", "respawn", "rebirth", "heal"})

---------------------------------------------------------------------
-- Punch multiplier (namecall hook)
---------------------------------------------------------------------
if hookmetamethod and getnamecallmethod then
    local old
    old = hookmetamethod(game, "__namecall", function(self, ...)
        local method = getnamecallmethod()
        if method == "FireServer" and state.punch_mult ~= 1 then
            for _, remote in ipairs(punch_remotes) do
                if self == remote then
                    local args = {...}
                    for i, v in ipairs(args) do
                        if type(v) == "number" then args[i] = v * state.punch_mult end
                    end
                    return old(self, unpack(args))
                end
            end
        end
        return old(self, ...)
    end)
end

---------------------------------------------------------------------
-- Punch force via attributes
---------------------------------------------------------------------
local function apply_punch_force()
    pcall(function() lp:SetAttribute("PunchForce", state.punch_force) end)
    pcall(function() lp:SetAttribute("PunchPower", state.punch_force) end)
    pcall(function() lp:SetAttribute("Knockback", state.punch_force) end)
    local char = get_char()
    if char then
        pcall(function() char:SetAttribute("PunchForce", state.punch_force) end)
        pcall(function() char:SetAttribute("PunchPower", state.punch_force) end)
        pcall(function() char:SetAttribute("Knockback", state.punch_force) end)
    end
end

---------------------------------------------------------------------
-- Movement loop
---------------------------------------------------------------------
RunService.Stepped:Connect(function()
    local hum = get_hum()
    if hum then
        hum.WalkSpeed = state.speed
        if hum.UseJumpPower then
            hum.JumpPower = state.jump
        else
            hum.JumpHeight = state.jump * 0.36
        end
        if state.god then
            hum.MaxHealth = 100
            hum.Health = 100
        end
    end
    if state.noclip then
        local char = get_char()
        if char then
            for _, part in ipairs(char:GetDescendants()) do
                if part:IsA("BasePart") and part.CanCollide then
                    part.CanCollide = false
                end
            end
        end
    end
end)

-- pulo infinito
UIS.JumpRequest:Connect(function()
    if state.inf_jump then
        local hum = get_hum()
        if hum then
            hum:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

---------------------------------------------------------------------
-- Fly
---------------------------------------------------------------------
local fly_bv, fly_bg

local function set_fly(on)
    state.fly = on
    local char = get_char()
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if on and root then
        fly_bv = new("BodyVelocity", {MaxForce = Vector3.new(1e5, 1e5, 1e5), Velocity = Vector3.zero, Parent = root})
        fly_bg = new("BodyGyro", {MaxTorque = Vector3.new(1e5, 1e5, 1e5), P = 1000, Parent = root})
    else
        if fly_bv then fly_bv:Destroy() end
        if fly_bg then fly_bg:Destroy() end
        fly_bv, fly_bg = nil, nil
    end
end

RunService.RenderStepped:Connect(function()
    if not state.fly or not fly_bv then return end
    local cam = workspace.CurrentCamera
    local dir = Vector3.zero
    if UIS:IsKeyDown(Enum.KeyCode.W) then dir += cam.CFrame.LookVector end
    if UIS:IsKeyDown(Enum.KeyCode.S) then dir -= cam.CFrame.LookVector end
    if UIS:IsKeyDown(Enum.KeyCode.A) then dir -= cam.CFrame.RightVector end
    if UIS:IsKeyDown(Enum.KeyCode.D) then dir += cam.CFrame.RightVector end
    if UIS:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.yAxis end
    if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then dir -= Vector3.yAxis end
    fly_bv.Velocity = dir.Magnitude > 0 and dir.Unit * state.fly_speed or Vector3.zero
end)

lp.CharacterAdded:Connect(function()
    if state.fly then
        task.wait(0.3)
        set_fly(true)
    end
end)

---------------------------------------------------------------------
-- Revive
---------------------------------------------------------------------
local function revive()
    for _, r in ipairs(revive_remotes) do
        pcall(function() r:FireServer() end)
    end
    local hum = get_hum()
    if hum then pcall(function() hum.Health = hum.MaxHealth end) end
    pcall(function() lp:LoadCharacter() end)
end

---------------------------------------------------------------------
-- Fullbright
---------------------------------------------------------------------
local saved = {}
local function set_fullbright(on)
    state.fullbright = on
    if on then
        saved.ambient = Lighting.Ambient
        saved.outdoor = Lighting.OutdoorAmbient
        saved.brightness = Lighting.Brightness
        saved.fogend = Lighting.FogEnd
        Lighting.Ambient = Color3.fromRGB(255, 255, 255)
        Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255)
        Lighting.Brightness = 3
        Lighting.FogEnd = 1e5
    else
        Lighting.Ambient = saved.ambient or Lighting.Ambient
        Lighting.OutdoorAmbient = saved.outdoor or Lighting.OutdoorAmbient
        Lighting.Brightness = saved.brightness or Lighting.Brightness
        Lighting.FogEnd = saved.fogend or Lighting.FogEnd
    end
end

---------------------------------------------------------------------
-- Anti-AFK
---------------------------------------------------------------------
local afk_conn
local function set_antiafk(on)
    state.antiafk = on
    if afk_conn then afk_conn:Disconnect() afk_conn = nil end
    if on then
        local vu = game:GetService("VirtualUser")
        afk_conn = lp.Idled:Connect(function()
            vu:CaptureController()
            vu:ClickButton2(Vector2.new())
        end)
    end
end

---------------------------------------------------------------------
-- UI
---------------------------------------------------------------------
local gui = new("ScreenGui", {
    Name = "StumblePanel",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, (gethui and gethui()) or game:GetService("CoreGui"))

local main = new("Frame", {
    Size = UDim2.fromOffset(460, 540),
    Position = UDim2.new(0.5, -230, 0.5, -270),
    BackgroundColor3 = Color3.fromRGB(14, 14, 18),
    BorderSizePixel = 0,
}, gui)
new("UICorner", {CornerRadius = UDim.new(0, 10)}, main)
new("UIStroke", {Color = Color3.fromRGB(60, 60, 80)}, main)

-- barra de título
local bar = new("Frame", {
    Size = UDim2.new(1, 0, 0, 38),
    BackgroundColor3 = Color3.fromRGB(20, 20, 26),
    BorderSizePixel = 0,
}, main)
new("UICorner", {CornerRadius = UDim.new(0, 10)}, bar)

local title = new("TextLabel", {
    Text = "Stumble Dash — Panel",
    Font = Enum.Font.GothamBold,
    TextSize = 14,
    TextColor3 = Color3.fromRGB(230, 230, 240),
    BackgroundTransparency = 1,
    Size = UDim2.new(1, -80, 1, 0),
    Position = UDim2.fromOffset(14, 0),
    TextXAlignment = Enum.TextXAlignment.Left,
}, bar)

local hide = new("TextButton", {
    Text = "—",
    Font = Enum.Font.GothamBold,
    TextSize = 14,
    TextColor3 = Color3.fromRGB(200, 200, 210),
    BackgroundTransparency = 1,
    Size = UDim2.fromOffset(28, 28),
    Position = UDim2.new(1, -36, 0, 5),
}, bar)
hide.MouseButton1Click:Connect(function() gui.Enabled = not gui.Enabled end)

-- arrastar
local dragging, drag_start, start_pos
bar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        drag_start = input.Position
        start_pos = main.Position
    end
end)
UIS.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - drag_start
        main.Position = UDim2.new(start_pos.X.Scale, start_pos.X.Offset + delta.X, start_pos.Y.Scale, start_pos.Y.Offset + delta.Y)
    end
end)
UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

local content = new("ScrollingFrame", {
    Size = UDim2.new(1, -20, 1, -48),
    Position = UDim2.fromOffset(10, 44),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 4,
    CanvasSize = UDim2.new(),
    AutomaticCanvasSize = Enum.AutomaticSize.Y,
}, main)
new("UIListLayout", {Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder}, content)

local function section(text)
    local lbl = new("TextLabel", {
        Text = text,
        Font = Enum.Font.GothamBold,
        TextSize = 11,
        TextColor3 = Color3.fromRGB(130, 90, 255),
        BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 24),
        TextXAlignment = Enum.TextXAlignment.Left,
    }, content)
    return lbl
end

local function slider(label, min, max, default, cb)
    local row = new("Frame", {Size = UDim2.new(1, 0, 0, 46), BackgroundTransparency = 1}, content)
    new("TextLabel", {
        Text = label,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        TextColor3 = Color3.fromRGB(200, 200, 210),
        BackgroundTransparency = 1,
        Size = UDim2.new(0.7, 0, 0, 16),
        TextXAlignment = Enum.TextXAlignment.Left,
    }, row)
    local val = new("TextLabel", {
        Text = tostring(default),
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        TextColor3 = Color3.fromRGB(130, 90, 255),
        BackgroundTransparency = 1,
        Size = UDim2.new(0.3, 0, 0, 16),
        TextXAlignment = Enum.TextXAlignment.Right,
    }, row)

    local track = new("Frame", {
        Size = UDim2.new(1, 0, 0, 6),
        Position = UDim2.fromOffset(0, 30),
        BackgroundColor3 = Color3.fromRGB(30, 30, 38),
        BorderSizePixel = 0,
    }, row)
    new("UICorner", {CornerRadius = UDim.new(1, 0)}, track)

    local fill = new("Frame", {
        Size = UDim2.new((default - min) / (max - min), 0, 1, 0),
        BackgroundColor3 = Color3.fromRGB(130, 90, 255),
        BorderSizePixel = 0,
    }, track)
    new("UICorner", {CornerRadius = UDim.new(1, 0)}, fill)

    local hold = false
    local function apply(x)
        local rel = math.clamp((x - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
        local v = min + (max - min) * rel
        v = math.floor(v * 10 + 0.5) / 10
        fill.Size = UDim2.new(rel, 0, 1, 0)
        val.Text = tostring(v)
        cb(v)
    end

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            hold = true
            apply(input.Position.X)
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if hold and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            apply(input.Position.X)
        end
    end)
    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            hold = false
        end
    end)
end

local function toggle(label, default, cb)
    local btn = new("TextButton", {
        Text = label,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        TextColor3 = Color3.fromRGB(200, 200, 210),
        BackgroundColor3 = Color3.fromRGB(24, 24, 32),
        BorderSizePixel = 0,
        Size = UDim2.new(1, 0, 0, 32),
        TextXAlignment = Enum.TextXAlignment.Left,
        AutoButtonColor = false,
    }, content)
    new("UICorner", {CornerRadius = UDim.new(0, 6)}, btn)
    local pad = new("Frame", {
        Size = UDim2.new(0, 16, 0, 16),
        Position = UDim2.new(1, -28, 0.5, -8),
        BackgroundColor3 = default and Color3.fromRGB(130, 90, 255) or Color3.fromRGB(45, 45, 55),
        BorderSizePixel = 0,
    }, btn)
    new("UICorner", {CornerRadius = UDim.new(1, 0)}, pad)
    local on = default
    btn.Text = "  " .. label
    btn.MouseButton1Click:Connect(function()
        on = not on
        pad.BackgroundColor3 = on and Color3.fromRGB(130, 90, 255) or Color3.fromRGB(45, 45, 55)
        cb(on)
    end)
end

local function button(label, cb)
    local btn = new("TextButton", {
        Text = label,
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        TextColor3 = Color3.fromRGB(235, 235, 245),
        BackgroundColor3 = Color3.fromRGB(40, 30, 70),
        BorderSizePixel = 0,
        Size = UDim2.new(1, 0, 0, 34),
        AutoButtonColor = true,
    }, content)
    new("UICorner", {CornerRadius = UDim.new(0, 6)}, btn)
    btn.MouseButton1Click:Connect(function() pcall(cb) end)
end

---------------------------------------------------------------------
-- Seções
---------------------------------------------------------------------
section("MOVIMENTO")
slider("Velocidade", 16, 500, 16, function(v) state.speed = v end)
slider("Força do pulo", 50, 500, 50, function(v) state.jump = v end)
toggle("Pulo infinito", false, function(on) state.inf_jump = on end)
toggle("Noclip", false, function(on) state.noclip = on end)
toggle("Voo", false, function(on) set_fly(on) end)
slider("Velocidade do voo", 10, 300, 60, function(v) state.fly_speed = v end)

section("COMBATE")
slider("Força do soco", 10, 1000, 100, function(v) state.punch_force = v; apply_punch_force() end)
slider("Multiplicador do soco", 1, 50, 1, function(v) state.punch_mult = v end)
toggle("Deus (vida infinita)", false, function(on) state.god = on end)
button("Reviver", revive)
button("Resetar personagem", function()
    local hum = get_hum()
    if hum then hum.Health = 0 end
end)

section("UTILIDADES")
toggle("Fullbright", false, set_fullbright)
toggle("Anti-AFK", false, set_antiafk)
button("Rejoin", function()
    game:GetService("TeleportService"):Teleport(game.PlaceId, lp)
end)

section("TELEPORTE")
local list = new("Frame", {Size = UDim2.new(1, 0, 0, 120), BackgroundTransparency = 1}, content)
new("UIListLayout", {Padding = UDim.new(0, 4)}, list)

local function refresh_list()
    for _, c in ipairs(list:GetChildren()) do
        if c:IsA("TextButton") then c:Destroy() end
    end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= lp then
            local b = new("TextButton", {
                Text = plr.Name,
                Font = Enum.Font.GothamMedium,
                TextSize = 11,
                TextColor3 = Color3.fromRGB(210, 210, 220),
                BackgroundColor3 = Color3.fromRGB(24, 24, 32),
                BorderSizePixel = 0,
                Size = UDim2.new(1, 0, 0, 26),
                TextXAlignment = Enum.TextXAlignment.Left,
                AutoButtonColor = false,
            }, list)
            new("UICorner", {CornerRadius = UDim.new(0, 5)}, b)
            b.Text = "  " .. plr.Name
            b.MouseButton1Click:Connect(function()
                local root = get_char() and get_char():FindFirstChild("HumanoidRootPart")
                local troot = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
                if root and troot then
                    root.CFrame = troot.CFrame + Vector3.new(0, 3, 0)
                end
            end)
        end
    end
    list.Size = UDim2.new(1, 0, 0, math.max(1, #Players:GetPlayers()) * 30)
end

Players.PlayerAdded:Connect(refresh_list)
Players.PlayerRemoving:Connect(function() task.wait(0.2) refresh_list() end)
refresh_list()

-- esconder com RightShift
UIS.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.RightShift then
        gui.Enabled = not gui.Enabled
    end
end)

-- aviso de remotes detectados
print(("[StumblePanel] punch remotes: %d | revive remotes: %d"):format(#punch_remotes, #revive_remotes))
