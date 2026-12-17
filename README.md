-- ==========================================
-- BloxLuau Hub | Obsidian UI Library
-- Made by BloxLuau & BloxLuauREVERSE
-- ==========================================

local repo = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/"
local Library = loadstring(game:HttpGet(repo .. "Library.lua"))()

-- Roblox Services
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local LightRed = Color3.fromRGB(255, 85, 85) -- Light red for bars, toggles & strokes
local HubLogo = "rbxthumb://type=Asset&id=103390658439478&w=150&h=150"

-- ==========================================
-- 1. Main Window (Obsidian)
-- ==========================================
local Window = Library:CreateWindow({
    Title = "   BloxLuau", -- Espaços extras afastam o logo para a esquerda
    Footer = "Made by BloxLuau & BloxLuauREVERSE",
    Icon = HubLogo,
    NotifySide = "Right",
    ShowCustomCursor = false,
})

-- Ajuste extra para empurrar a logo mais para a esquerda no cabeçalho
task.spawn(function()
    local gui = Library.ScreenGui or (gethui and gethui():FindFirstChild("Obsidian")) or game:GetService("CoreGui"):FindFirstChild("Obsidian")
    if gui then
        for _, obj in ipairs(gui:GetDescendants()) do
            if obj:IsA("TextLabel") and obj.Text:find("BloxLuau") then
                local parent = obj.Parent
                local listLayout = parent and parent:FindFirstChildOfClass("UIListLayout")
                if listLayout then
                    listLayout.Padding = UDim.new(0, 14) -- Aumenta o espaço entre o logo e o texto
                end
                break
            end
        end
    end
end)

-- ==========================================
-- 2. Apply Light Red Theme (Replaces Purple)
-- ==========================================
if Library.Scheme then
    Library.Scheme.AccentColor = LightRed
    Library.Scheme.OutlineColor = Color3.fromRGB(60, 25, 25)
else
    Library.AccentColor = LightRed
end
Library:UpdateColorsUsingRegistry()

-- ==========================================
-- 3. "Main" Tab & Controls
-- ==========================================
local MainTab = Window:AddTab("Main", "home")
local MovementBox = MainTab:AddLeftGroupbox("Movement & Character")
local ExtraBox = MainTab:AddRightGroupbox("Utilities")

-- State Settings
local Settings = {
    WalkSpeedEnabled = false,
    WalkSpeedValue = 16,
    JumpPowerEnabled = false,
    JumpPowerValue = 50,
    InfJump = false,
    Noclip = false,
    FOVValue = 70
}

-- WalkSpeed
MovementBox:AddToggle("EnableWalkSpeed", {
    Text = "Enable WalkSpeed",
    Default = false,
    Callback = function(Value)
        Settings.WalkSpeedEnabled = Value
        local char = LocalPlayer.Character
        if not Value and char and char:FindFirstChildOfClass("Humanoid") then
            char:FindFirstChildOfClass("Humanoid").WalkSpeed = 16
        end
    end
})

MovementBox:AddSlider("WalkSpeedSlider", {
    Text = "WalkSpeed",
    Default = 16,
    Min = 16,
    Max = 250,
    Rounding = 0,
    Callback = function(Value)
        Settings.WalkSpeedValue = Value
    end
})

MovementBox:AddDivider()

-- JumpPower
MovementBox:AddToggle("EnableJumpPower", {
    Text = "Enable JumpPower",
    Default = false,
    Callback = function(Value)
        Settings.JumpPowerEnabled = Value
        local char = LocalPlayer.Character
        if not Value and char and char:FindFirstChildOfClass("Humanoid") then
            char:FindFirstChildOfClass("Humanoid").JumpPower = 50
        end
    end
})

MovementBox:AddSlider("JumpPowerSlider", {
    Text = "JumpPower",
    Default = 50,
    Min = 50,
    Max = 300,
    Rounding = 0,
    Callback = function(Value)
        Settings.JumpPowerValue = Value
    end
})

MovementBox:AddDivider()

-- Infinite Jump
MovementBox:AddToggle("InfJumpToggle", {
    Text = "Infinite Jump",
    Default = false,
    Callback = function(Value)
        Settings.InfJump = Value
    end
})

-- Noclip
MovementBox:AddToggle("NoclipToggle", {
    Text = "Noclip",
    Default = false,
    Callback = function(Value)
        Settings.Noclip = Value
    end
})

-- ==========================================
-- 4. Right Groupbox (Utilities)
-- ==========================================
ExtraBox:AddSlider("FOVSlider", {
    Text = "Field of View (FOV)",
    Default = 70,
    Min = 70,
    Max = 120,
    Rounding = 0,
    Callback = function(Value)
        Settings.FOVValue = Value
        if workspace.CurrentCamera then
            workspace.CurrentCamera.FieldOfView = Value
        end
    end
})

ExtraBox:AddButton({
    Text = "Reset Character",
    Func = function()
        local char = LocalPlayer.Character
        if char and char:FindFirstChildOfClass("Humanoid") then
            char:FindFirstChildOfClass("Humanoid").Health = 0
        end
    end
})

ExtraBox:AddButton({
    Text = "Anti-AFK",
    Func = function()
        local VirtualUser = game:GetService("VirtualUser")
        LocalPlayer.Idled:Connect(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
        Library:Notify("Anti-AFK enabled!", 3)
    end
})

-- ==========================================
-- 5. Execution Loops
-- ==========================================
RunService.Stepped:Connect(function()
    local char = LocalPlayer.Character
    if not char then return end

    local humanoid = char:FindFirstChildOfClass("Humanoid")
    if humanoid then
        if Settings.WalkSpeedEnabled then
            humanoid.WalkSpeed = Settings.WalkSpeedValue
        end
        if Settings.JumpPowerEnabled then
            humanoid.UseJumpPower = true
            humanoid.JumpPower = Settings.JumpPowerValue
        end
    end

    if Settings.Noclip then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end
    end
end)

UserInputService.JumpRequest:Connect(function()
    if Settings.InfJump then
        local char = LocalPlayer.Character
        local humanoid = char and char:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

Library:Notify("BloxLuau loaded! Welcome.", 4)


-- ==========================================
-- 6. "ESP" Tab & Controls
-- ==========================================
local ESPTab = Window:AddTab("ESP", "eye")
local ESPVisualsBox = ESPTab:AddLeftGroupbox("ESP Visuals")
local ESPFiltersBox = ESPTab:AddRightGroupbox("Target Filters")

local ESPSettings = {
    Box = false,
    HealthBar = false,
    Skeleton = false,
    Tracers = false,
    NameTag = false,
    LookDirection = false,
    Chams = false,
    InArena = false,
    DeadPlayers = false
}

-- Left Groupbox: Visual Options
ESPVisualsBox:AddToggle("ESPBox", {
    Text = "2D Box ESP",
    Default = false,
    Callback = function(Value)
        ESPSettings.Box = Value
    end
})

ESPVisualsBox:AddToggle("ESPHealthBar", {
    Text = "Health Bar",
    Default = false,
    Callback = function(Value)
        ESPSettings.HealthBar = Value
    end
})

ESPVisualsBox:AddToggle("ESPSkeleton", {
    Text = "Skeleton ESP",
    Default = false,
    Callback = function(Value)
        ESPSettings.Skeleton = Value
    end
})

ESPVisualsBox:AddToggle("ESPTracers", {
    Text = "Line Tracers",
    Default = false,
    Callback = function(Value)
        ESPSettings.Tracers = Value
    end
})

ESPVisualsBox:AddToggle("ESPNameTag", {
    Text = "NameTag (Health & Distance)",
    Default = false,
    Callback = function(Value)
        ESPSettings.NameTag = Value
    end
})

ESPVisualsBox:AddToggle("ESPLookDir", {
    Text = "Look Direction",
    Default = false,
    Callback = function(Value)
        ESPSettings.LookDirection = Value
    end
})

ESPVisualsBox:AddToggle("ESPChams", {
    Text = "Chams (Highlight)",
    Default = false,
    Callback = function(Value)
        ESPSettings.Chams = Value
    end
})

-- Right Groupbox: Folder Filters (Alive/Alives & Dead)
ESPFiltersBox:AddToggle("ESPInArena", {
    Text = "In Arena Players",
    Default = false,
    Callback = function(Value)
        ESPSettings.InArena = Value
    end
})

ESPFiltersBox:AddToggle("ESPDeadPlayers", {
    Text = "Dead Players",
    Default = false,
    Callback = function(Value)
        ESPSettings.DeadPlayers = Value
    end
})

-- ==========================================
-- 7. ESP Drawing & Highlight Engine
-- ==========================================
local Camera = workspace.CurrentCamera
local ESPObjects = {}

local R15Connections = {
    {"Head", "UpperTorso"},
    {"UpperTorso", "LowerTorso"},
    {"UpperTorso", "LeftUpperArm"},
    {"LeftUpperArm", "LeftLowerArm"},
    {"LeftLowerArm", "LeftHand"},
    {"UpperTorso", "RightUpperArm"},
    {"RightUpperArm", "RightLowerArm"},
    {"RightLowerArm", "RightHand"},
    {"LowerTorso", "LeftUpperLeg"},
    {"LeftUpperLeg", "LeftLowerLeg"},
    {"LeftLowerLeg", "LeftFoot"},
    {"LowerTorso", "RightUpperLeg"},
    {"RightUpperLeg", "RightLowerLeg"},
    {"RightLowerLeg", "RightFoot"}
}

local R6Connections = {
    {"Head", "Torso"},
    {"Torso", "Left Arm"},
    {"Torso", "Right Arm"},
    {"Torso", "Left Leg"},
    {"Torso", "Right Leg"}
}

local function CreateDrawing(type, props)
    local obj = Drawing.new(type)
    for k, v in pairs(props) do
        obj[k] = v
    end
    return obj
end

local function CreatePlayerESP(player)
    local data = {
        BoxOutline = CreateDrawing("Square", {
            Thickness = 3,
            Color = Color3.fromRGB(0, 0, 0),
            Filled = false,
            Transparency = 1,
            Visible = false
        }),
        Box = CreateDrawing("Square", {
            Thickness = 1.5,
            Color = LightRed,
            Filled = false,
            Transparency = 1,
            Visible = false
        }),
        HealthBarOutline = CreateDrawing("Square", {
            Thickness = 1,
            Color = Color3.fromRGB(0, 0, 0),
            Filled = true,
            Transparency = 1,
            Visible = false
        }),
        HealthBar = CreateDrawing("Square", {
            Thickness = 1,
            Color = Color3.fromRGB(85, 255, 85),
            Filled = true,
            Transparency = 1,
            Visible = false
        }),
        Tracer = CreateDrawing("Line", {
            Thickness = 1.5,
            Color = LightRed,
            Transparency = 1,
            Visible = false
        }),
        LookLine = CreateDrawing("Line", {
            Thickness = 2,
            Color = Color3.fromRGB(255, 200, 85),
            Transparency = 1,
            Visible = false
        }),
        NameTag = CreateDrawing("Text", {
            Size = 14,
            Center = true,
            Outline = true,
            Color = Color3.fromRGB(255, 255, 255),
            Visible = false
        }),
        SkeletonLines = {},
        Highlight = nil
    }

    for i = 1, 14 do
        data.SkeletonLines[i] = CreateDrawing("Line", {
            Thickness = 1.5,
            Color = LightRed,
            Transparency = 1,
            Visible = false
        })
    end

    ESPObjects[player] = data
end

local function RemovePlayerESP(player)
    local data = ESPObjects[player]
    if data then
        data.BoxOutline:Remove()
        data.Box:Remove()
        data.HealthBarOutline:Remove()
        data.HealthBar:Remove()
        data.Tracer:Remove()
        data.LookLine:Remove()
        data.NameTag:Remove()
        for _, line in ipairs(data.SkeletonLines) do
            line:Remove()
        end
        if data.Highlight then
            data.Highlight:Destroy()
        end
        ESPObjects[player] = nil
    end
end

local function HideESP(data)
    data.BoxOutline.Visible = false
    data.Box.Visible = false
    data.HealthBarOutline.Visible = false
    data.HealthBar.Visible = false
    data.Tracer.Visible = false
    data.LookLine.Visible = false
    data.NameTag.Visible = false
    for _, line in ipairs(data.SkeletonLines) do
        line.Visible = false
    end
    if data.Highlight then
        data.Highlight.Enabled = false
    end
end

local function ShouldShowPlayer(character)
    if not character or not character.Parent then return false end

    local aliveFolder = workspace:FindFirstChild("Alive") or workspace:FindFirstChild("Alives")
    local deadFolder = workspace:FindFirstChild("Dead")

    local isAlive = aliveFolder and character:IsDescendantOf(aliveFolder)
    local isDead = deadFolder and character:IsDescendantOf(deadFolder)

    if ESPSettings.InArena and isAlive then
        return true
    end
    if ESPSettings.DeadPlayers and isDead then
        return true
    end

    return false
end

for _, player in ipairs(Players:GetPlayers()) do
    if player ~= LocalPlayer then
        CreatePlayerESP(player)
    end
end

Players.PlayerAdded:Connect(function(player)
    if player ~= LocalPlayer then
        CreatePlayerESP(player)
    end
end)

Players.PlayerRemoving:Connect(RemovePlayerESP)

-- Render Loop
RunService.RenderStepped:Connect(function()
    Camera = workspace.CurrentCamera
    if not Camera then return end

    local myChar = LocalPlayer.Character
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")

    for player, data in pairs(ESPObjects) do
        local char = player.Character
        local humanoid = char and char:FindFirstChildOfClass("Humanoid")
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local head = char and char:FindFirstChild("Head")

        local anyVisualOn = ESPSettings.Box or ESPSettings.HealthBar or ESPSettings.Skeleton
            or ESPSettings.Tracers or ESPSettings.NameTag or ESPSettings.LookDirection or ESPSettings.Chams

        if not anyVisualOn or not char or not humanoid or not root or not head or not ShouldShowPlayer(char) then
            HideESP(data)
            continue
        end

        -- Chams (Highlight works even off-screen)
        if ESPSettings.Chams then
            if not data.Highlight or data.Highlight.Parent ~= char then
                if data.Highlight then data.Highlight:Destroy() end
                local hl = Instance.new("Highlight")
                hl.Name = "BloxLuauChams"
                hl.FillColor = LightRed
                hl.OutlineColor = Color3.fromRGB(255, 255, 255)
                hl.FillTransparency = 0.55
                hl.OutlineTransparency = 0
                hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                hl.Parent = char
                data.Highlight = hl
            end
            data.Highlight.Enabled = true
        elseif data.Highlight then
            data.Highlight.Enabled = false
        end

        local rootPos, onScreen = Camera:WorldToViewportPoint(root.Position)
        if not onScreen then
            data.BoxOutline.Visible = false
            data.Box.Visible = false
            data.HealthBarOutline.Visible = false
            data.HealthBar.Visible = false
            data.Tracer.Visible = false
            data.LookLine.Visible = false
            data.NameTag.Visible = false
            for _, line in ipairs(data.SkeletonLines) do
                line.Visible = false
            end
            continue
        end

        -- Calculate 2D Bounding Box dimensions
        local topPos = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.8, 0))
        local bottomPos = Camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3, 0))
        local boxHeight = math.abs(bottomPos.Y - topPos.Y)
        local boxWidth = boxHeight * 0.6
        local boxX = rootPos.X - (boxWidth / 2)
        local boxY = topPos.Y

        -- 1. 2D Box ESP
        if ESPSettings.Box then
            data.BoxOutline.Size = Vector2.new(boxWidth, boxHeight)
            data.BoxOutline.Position = Vector2.new(boxX, boxY)
            data.BoxOutline.Visible = true

            data.Box.Size = Vector2.new(boxWidth, boxHeight)
            data.Box.Position = Vector2.new(boxX, boxY)
            data.Box.Visible = true
        else
            data.BoxOutline.Visible = false
            data.Box.Visible = false
        end

        -- 2. Health Bar
        if ESPSettings.HealthBar then
            local hpRatio = math.clamp(humanoid.Health / math.max(humanoid.MaxHealth, 1), 0, 1)
            local barWidth = 3
            local barX = boxX - 6
            local filledHeight = boxHeight * hpRatio

            data.HealthBarOutline.Size = Vector2.new(barWidth + 2, boxHeight + 2)
            data.HealthBarOutline.Position = Vector2.new(barX - 1, boxY - 1)
            data.HealthBarOutline.Visible = true

            data.HealthBar.Size = Vector2.new(barWidth, filledHeight)
            data.HealthBar.Position = Vector2.new(barX, boxY + (boxHeight - filledHeight))
            data.HealthBar.Color = Color3.fromRGB(255 * (1 - hpRatio), 255 * hpRatio, 60)
            data.HealthBar.Visible = true
        else
            data.HealthBarOutline.Visible = false
            data.HealthBar.Visible = false
        end

        -- 3. Line Tracers
        if ESPSettings.Tracers then
            data.Tracer.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
            data.Tracer.To = Vector2.new(rootPos.X, bottomPos.Y)
            data.Tracer.Visible = true
        else
            data.Tracer.Visible = false
        end

        -- 4. NameTag (Name | Health | Distance)
        if ESPSettings.NameTag then
            local dist = myRoot and math.floor((myRoot.Position - root.Position).Magnitude) or math.floor(rootPos.Z)
            local hp = math.floor(humanoid.Health)
            local maxHp = math.floor(humanoid.MaxHealth)

            data.NameTag.Position = Vector2.new(rootPos.X, boxY - 18)
            data.NameTag.Text = string.format("%s | %d/%d HP | %dm", player.Name, hp, maxHp, dist)
            data.NameTag.Visible = true
        else
            data.NameTag.Visible = false
        end

        -- 5. Look Direction
        if ESPSettings.LookDirection then
            local headScreen, headVis = Camera:WorldToViewportPoint(head.Position)
            local lookEnd, lookVis = Camera:WorldToViewportPoint(head.Position + (head.CFrame.LookVector * 6))
            if headVis and lookVis then
                data.LookLine.From = Vector2.new(headScreen.X, headScreen.Y)
                data.LookLine.To = Vector2.new(lookEnd.X, lookEnd.Y)
                data.LookLine.Visible = true
            else
                data.LookLine.Visible = false
            end
        else
            data.LookLine.Visible = false
        end

        -- 6. Skeleton ESP
        if ESPSettings.Skeleton then
            local connections = (humanoid.RigType == Enum.HumanoidRigType.R15) and R15Connections or R6Connections
            for i, line in ipairs(data.SkeletonLines) do
                local pair = connections[i]
                if pair then
                    local partA = char:FindFirstChild(pair[1])
                    local partB = char:FindFirstChild(pair[2])
                    if partA and partB then
                        local posA, visA = Camera:WorldToViewportPoint(partA.Position)
                        local posB, visB = Camera:WorldToViewportPoint(partB.Position)
                        if visA and visB then
                            line.From = Vector2.new(posA.X, posA.Y)
                            line.To = Vector2.new(posB.X, posB.Y)
                            line.Visible = true
                        else
                            line.Visible = false
                        end
                    else
                        line.Visible = false
                    end
                else
                    line.Visible = false
                end
            end
        else
            for _, line in ipairs(data.SkeletonLines) do
                line.Visible = false
            end
        end
    end
end)
