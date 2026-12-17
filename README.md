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
    Footer = "Made by BloxLuauREVERSE",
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

-- ==========================================
-- 8. "Combat" Tab & Controls
-- ==========================================
local CombatTab = Window:AddTab("Combat", "swords")
local ParryBox = CombatTab:AddLeftGroupbox("Ball Defense & Offense")
local SurvivalBox = CombatTab:AddRightGroupbox("Position & Anti-Proximity")

local CombatSettings = {
    AutoParry = false,
    AutoSpam = false,
    SpamDistance = 16,
    CurveShot = false,
    CurveDirection = "Up",
    AutoAbility = false,
    AbilityDistance = 14,
    SafeZone = false,
    DodgeClosePlayers = false,
    Keep100Studs = false
}

-- Left Groupbox: Ball Defense & Offense
ParryBox:AddToggle("AutoParryToggle", {
    Text = "Auto Parry",
    Default = false,
    Callback = function(Value)
        CombatSettings.AutoParry = Value
    end
})

ParryBox:AddDivider()

ParryBox:AddToggle("AutoSpamToggle", {
    Text = "Auto Spam (Clash Mode)",
    Default = false,
    Callback = function(Value)
        CombatSettings.AutoSpam = Value
    end
})

ParryBox:AddSlider("SpamDistSlider", {
    Text = "Clash Detection Distance",
    Default = 16,
    Min = 8,
    Max = 35,
    Rounding = 0,
    Callback = function(Value)
        CombatSettings.SpamDistance = Value
    end
})

ParryBox:AddDivider()

ParryBox:AddToggle("CurveShotToggle", {
    Text = "Curve Shot (Camera Flick)",
    Default = false,
    Callback = function(Value)
        CombatSettings.CurveShot = Value
    end
})

ParryBox:AddDropdown("CurveDirDropdown", {
    Values = {"Up", "Left", "Right", "Random"},
    Default = 1,
    Multi = false,
    Text = "Curve Direction",
    Callback = function(Value)
        CombatSettings.CurveDirection = Value
    end
})

ParryBox:AddDivider()

ParryBox:AddToggle("AutoAbilityToggle", {
    Text = "Auto Ability (Panic Use)",
    Default = false,
    Callback = function(Value)
        CombatSettings.AutoAbility = Value
    end
})

ParryBox:AddSlider("AbilityDistSlider", {
    Text = "Ability Trigger Distance",
    Default = 14,
    Min = 6,
    Max = 30,
    Rounding = 0,
    Callback = function(Value)
        CombatSettings.AbilityDistance = Value
    end
})

-- Right Groupbox: Safe Zone & Anti-Proximity
local SafeZonePillar = nil
local SavedPositionCFrame = nil

local function ToggleSafeZone(state)
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")

    if state then
        if not root then return end
        SavedPositionCFrame = root.CFrame

        local pillarHeight = 140
        local pillar = Instance.new("Part")
        pillar.Name = "BloxLuauSafePillar"
        pillar.Size = Vector3.new(14, pillarHeight, 14)
        pillar.Anchored = true
        pillar.CanCollide = true
        pillar.Material = Enum.Material.SmoothPlastic
        pillar.Color = Color3.fromRGB(25, 25, 25)
        pillar.CFrame = CFrame.new(root.Position.X, root.Position.Y + (pillarHeight / 2) - 3, root.Position.Z)
        pillar.Parent = workspace

        local highlight = Instance.new("SelectionBox")
        highlight.Adornee = pillar
        highlight.Color3 = LightRed
        highlight.LineThickness = 0.05
        highlight.Parent = pillar

        SafeZonePillar = pillar
        root.CFrame = CFrame.new(pillar.Position.X, pillar.Position.Y + (pillarHeight / 2) + 3.5, pillar.Position.Z)
    else
        if SafeZonePillar then
            SafeZonePillar:Destroy()
            SafeZonePillar = nil
        end
        if root and SavedPositionCFrame then
            root.CFrame = SavedPositionCFrame
            SavedPositionCFrame = nil
        end
    end
end

SurvivalBox:AddToggle("SafeZoneToggle", {
    Text = "Safe Zone (High Pillar)",
    Default = false,
    Callback = function(Value)
        CombatSettings.SafeZone = Value
        ToggleSafeZone(Value)
    end
})

SurvivalBox:AddDivider()

SurvivalBox:AddToggle("DodgeCloseToggle", {
    Text = "Teleport Back on Close Player",
    Default = false,
    Callback = function(Value)
        CombatSettings.DodgeClosePlayers = Value
    end
})

SurvivalBox:AddToggle("Keep100StudsToggle", {
    Text = "Keep 100 Studs Distance",
    Default = false,
    Callback = function(Value)
        CombatSettings.Keep100Studs = Value
    end
})

-- ==========================================
-- 9. Auto Parry, Curve, Spam & Ability Engine
-- ==========================================
local VirtualInputManager = game:GetService("VirtualInputManager")

local PASTA_BOLAS = "Balls"
local NOME_HIGHLIGHT = "ParryHighlighter"
local TEMPO_ANTECEDENCIA_CLIQUE = 0.28
local INTERVALO_SCAN_BOLAS = 0.01
local RAIO_HITBOX_JOGADOR = 5.0
local COOLDOWN_ABSOLUTO = 0.25

local ultimoClique = 0
local ultimoSpam = 0
local ultimaHabilidade = 0
local ultimoScanBolas = 0
local jaDefendeuNesteHighlight = false
local partesAlvo = {}
local estadoBolas = {}

local function obterMeuPersonagemEmAlive()
    local pastaAlive = workspace:FindFirstChild("Alive") or workspace:FindFirstChild("Alives")
    if pastaAlive then
        local charNaPasta = pastaAlive:FindFirstChild(LocalPlayer.Name)
        if charNaPasta then
            return charNaPasta
        end
    end
    return LocalPlayer.Character
end

local function estaComParryHighlight(char)
    if not char then return false end

    local highlight = char:FindFirstChild(NOME_HIGHLIGHT) or char:FindFirstChildWhichIsA("Highlight")
    if not highlight or not highlight:IsA("Highlight") or not highlight.Enabled then
        return false
    end

    if highlight.Name == NOME_HIGHLIGHT then
        return true
    end

    local corFill = highlight.FillColor
    local corOutline = highlight.OutlineColor
    return (corFill.R > 0.6 and corFill.G < 0.35 and corFill.B < 0.35)
        or (corOutline.R > 0.6 and corOutline.G < 0.35 and corOutline.B < 0.35)
end

local function atualizarListaBolas()
    table.clear(partesAlvo)

    local pasta = workspace:FindFirstChild(PASTA_BOLAS)
    if not pasta then return end

    for _, child in ipairs(pasta:GetChildren()) do
        if child:IsA("BasePart") then
            table.insert(partesAlvo, child)
        elseif child:IsA("Model") then
            local partePrincipal = child.PrimaryPart or child:FindFirstChildWhichIsA("BasePart")
            if partePrincipal then
                table.insert(partesAlvo, partePrincipal)
            end
        end
    end
end

-- Executes a fast camera flick on parry so the ball curves
local function executarCurveFlick()
    if not CombatSettings.CurveShot then return end
    local cam = workspace.CurrentCamera
    if not cam then return end

    local originalCFrame = cam.CFrame
    local dir = CombatSettings.CurveDirection
    if dir == "Random" then
        local opts = {"Up", "Left", "Right"}
        dir = opts[math.random(1, #opts)]
    end

    local flickAngle = CFrame.new()
    if dir == "Up" then
        flickAngle = CFrame.Angles(math.rad(65), 0, 0)
    elseif dir == "Left" then
        flickAngle = CFrame.Angles(0, math.rad(75), 0)
    elseif dir == "Right" then
        flickAngle = CFrame.Angles(0, math.rad(-75), 0)
    end

    cam.CFrame = originalCFrame * flickAngle
    task.delay(0.045, function()
        if workspace.CurrentCamera then
            workspace.CurrentCamera.CFrame = originalCFrame
        end
    end)
end

local function dispararDefesa(ignorarCooldown)
    local agora = os.clock()
    if not ignorarCooldown and (agora - ultimoClique < COOLDOWN_ABSOLUTO) then
        return false
    end
    ultimoClique = agora

    task.spawn(function()
        executarCurveFlick()
        VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.F, false, game)
        task.wait(0.012)
        VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.F, false, game)
    end)

    return true
end

local function dispararHabilidade()
    local agora = os.clock()
    if agora - ultimaHabilidade < 1.5 then return end
    ultimaHabilidade = agora

    task.spawn(function()
        VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.Q, false, game)
        task.wait(0.015)
        VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.Q, false, game)
    end)
end

local function obterDadosMovimento(part, agora)
    local posAtual = part.Position
    local estado = estadoBolas[part]

    if not estado then
        estado = {
            pos = posAtual,
            tempo = agora,
            ultimaDirecao = Vector3.zero,
            taxaCurva = Vector3.zero
        }
        estadoBolas[part] = estado
        return Vector3.zero, estado
    end

    local velFisica = part.AssemblyLinearVelocity
    local velocidade = velFisica
    local dt = agora - estado.tempo

    if velFisica.Magnitude <= 1 then
        velocidade = (dt > 0) and ((posAtual - estado.pos) / dt) or Vector3.zero
    end

    if velocidade.Magnitude > 2 and dt > 0 and dt < 0.25 then
        local dirAtual = velocidade.Unit
        if estado.ultimaDirecao.Magnitude > 0 then
            local mudancaAngulo = estado.ultimaDirecao:Dot(dirAtual)
            if mudancaAngulo < 0.25 then
                estado.taxaCurva = Vector3.zero
            else
                local deltaDir = (dirAtual - estado.ultimaDirecao) / dt
                estado.taxaCurva = estado.taxaCurva:Lerp(deltaDir, 0.5)
            end
        end
        estado.ultimaDirecao = dirAtual
    end

    estado.pos = posAtual
    estado.tempo = agora

    return velocidade, estado
end

RunService.PreRender:Connect(function()
    local anyCombatActive = CombatSettings.AutoParry or CombatSettings.AutoSpam or CombatSettings.AutoAbility
    if not anyCombatActive then
        jaDefendeuNesteHighlight = false
        return
    end

    local agora = os.clock()

    if agora - ultimoScanBolas >= INTERVALO_SCAN_BOLAS then
        ultimoScanBolas = agora
        atualizarListaBolas()

        for part in pairs(estadoBolas) do
            if not part or not part.Parent then
                estadoBolas[part] = nil
            end
        end
    end

    local char = obterMeuPersonagemEmAlive()
    if not char then
        jaDefendeuNesteHighlight = false
        return
    end

    local root = char:FindFirstChild("HumanoidRootPart")
    local humanoid = char:FindFirstChildOfClass("Humanoid")
    if not root or not humanoid or humanoid.Health <= 0 then
        jaDefendeuNesteHighlight = false
        return
    end

    -- Check closest ball & closest enemy for Auto Spam / Auto Ability
    local menorDistBola = math.huge
    for _, part in ipairs(partesAlvo) do
        if part and part.Parent then
            local d = (part.Position - root.Position).Magnitude
            if d < menorDistBola then
                menorDistBola = d
            end
        end
    end

    local souAlvo = estaComParryHighlight(char)

    -- Auto Ability: Triggers Q if ball is dangerously close while targeted
    if CombatSettings.AutoAbility and souAlvo and menorDistBola <= CombatSettings.AbilityDistance then
        dispararHabilidade()
    end

    -- Auto Spam (Clash Mode): Rapidly parries when an enemy is in melee clash range and ball is near
    if CombatSettings.AutoSpam and menorDistBola <= (CombatSettings.SpamDistance + 10) then
        local aliveFolder = workspace:FindFirstChild("Alive") or workspace:FindFirstChild("Alives")
        local inimigoPerto = false

        for _, other in ipairs(Players:GetPlayers()) do
            if other ~= LocalPlayer and other.Character then
                local oChar = other.Character
                if not aliveFolder or oChar:IsDescendantOf(aliveFolder) then
                    local oRoot = oChar:FindFirstChild("HumanoidRootPart")
                    if oRoot and (oRoot.Position - root.Position).Magnitude <= CombatSettings.SpamDistance then
                        inimigoPerto = true
                        break
                    end
                end
            end
        end

        if inimigoPerto and (agora - ultimoSpam >= 0.04) then
            ultimoSpam = agora
            dispararDefesa(true)
            return
        end
    end

    -- Standard Auto Parry Logic
    if not CombatSettings.AutoParry then
        jaDefendeuNesteHighlight = false
        return
    end

    if not souAlvo then
        jaDefendeuNesteHighlight = false
        return
    end

    if jaDefendeuNesteHighlight then
        return
    end

    local velJogador = root.AssemblyLinearVelocity
    local pingCompleto = math.clamp(LocalPlayer:GetNetworkPing(), 0.02, 0.30)
    local posJogadorPrevista = root.Position + (velJogador * (pingCompleto * 0.5))

    local menorTempoImpacto = math.huge

    for _, part in ipairs(partesAlvo) do
        if part and part.Parent then
            local velocidade, estado = obterDadosMovimento(part, agora)
            local rapidez = velocidade.Magnitude

            if rapidez > 1.5 then
                local direcaoBola = velocidade.Unit
                local vetorParaJogador = posJogadorPrevista - part.Position
                local distancia = vetorParaJogador.Magnitude

                if distancia > 0.05 then
                    local direcaoParaJogador = vetorParaJogador.Unit
                    local alinhamentoReto = direcaoBola:Dot(direcaoParaJogador)

                    if alinhamentoReto > 0.1 then
                        local velAproximacao = math.max(rapidez * 0.6, rapidez - velJogador:Dot(direcaoParaJogador))
                        local distanciaEfetiva = math.max(0, distancia - RAIO_HITBOX_JOGADOR)
                        local tempoParaImpacto = distanciaEfetiva / velAproximacao

                        local tempoProjecaoCurva = math.clamp(tempoParaImpacto, 0.05, 0.30)
                        local vetorCurvado = direcaoBola + (estado.taxaCurva * tempoProjecaoCurva)
                        local direcaoCurvada = (vetorCurvado.Magnitude > 0.01) and vetorCurvado.Unit or direcaoBola

                        local alinhamentoCurva = direcaoCurvada:Dot(direcaoParaJogador)
                        local melhorAlinhamento = math.max(alinhamentoReto, alinhamentoCurva)

                        if melhorAlinhamento >= 0.55 then
                            local projecao = vetorParaJogador:Dot(direcaoBola)
                            local pontoMaisProximo = part.Position + (direcaoBola * projecao)
                            local distanciaLateral = (posJogadorPrevista - pontoMaisProximo).Magnitude
                            local raioTotal = RAIO_HITBOX_JOGADOR + (part.Size.Magnitude * 0.35)
                            local temCurvaForte = estado.taxaCurva.Magnitude > 1.5

                            if distanciaLateral <= raioTotal or temCurvaForte then
                                if tempoParaImpacto < menorTempoImpacto then
                                    menorTempoImpacto = tempoParaImpacto
                                end
                            end
                        end
                    end
                end
            end
        end
    end

    local janelaIdeal = TEMPO_ANTECEDENCIA_CLIQUE + (pingCompleto * 0.7)
    if menorTempoImpacto <= janelaIdeal then
        if dispararDefesa(false) then
            jaDefendeuNesteHighlight = true
        end
    end
end)

-- ==========================================
-- 10. Anti-Proximity & Wall-Safe Teleport Loop
-- ==========================================
local LastDodgeTime = 0

local function GetSafeWallPosition(originPos, direction, desiredDistance, ignoreList)
    local flatDir = Vector3.new(direction.X, 0, direction.Z)
    if flatDir.Magnitude < 0.01 then
        flatDir = Vector3.new(0, 0, 1)
    else
        flatDir = flatDir.Unit
    end

    local rayParams = RaycastParams.new()
    rayParams.FilterType = Enum.RaycastFilterType.Exclude
    rayParams.FilterDescendantsInstances = ignoreList

    local result = workspace:Raycast(originPos, flatDir * desiredDistance, rayParams)
    if result then
        local safeDist = math.max(0, result.Distance - 3.5)
        return originPos + (flatDir * safeDist)
    end

    return originPos + (flatDir * desiredDistance)
end

RunService.Heartbeat:Connect(function()
    if not CombatSettings.DodgeClosePlayers and not CombatSettings.Keep100Studs then
        return
    end

    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local humanoid = char and char:FindFirstChildOfClass("Humanoid")
    if not root or not humanoid or humanoid.Health <= 0 then
        return
    end

    local aliveFolder = workspace:FindFirstChild("Alive") or workspace:FindFirstChild("Alives")
    local ignoreList = {char}
    if SafeZonePillar then
        table.insert(ignoreList, SafeZonePillar)
    end

    for _, otherPlayer in ipairs(Players:GetPlayers()) do
        if otherPlayer ~= LocalPlayer and otherPlayer.Character then
            local otherChar = otherPlayer.Character
            if aliveFolder and not otherChar:IsDescendantOf(aliveFolder) then
                continue
            end

            local otherRoot = otherChar:FindFirstChild("HumanoidRootPart")
            if otherRoot then
                local offset = root.Position - otherRoot.Position
                local flatOffset = Vector3.new(offset.X, 0, offset.Z)
                local dist = flatOffset.Magnitude

                if CombatSettings.Keep100Studs and dist < 100 then
                    local awayDir = (dist > 0.1) and flatOffset.Unit or (-root.CFrame.LookVector)
                    local neededPush = (100 - dist) + 2
                    local targetPos = GetSafeWallPosition(root.Position, awayDir, neededPush, ignoreList)
                    root.CFrame = CFrame.new(targetPos) * (root.CFrame - root.CFrame.Position)
                    break

                elseif CombatSettings.DodgeClosePlayers and dist < 25 then
                    local now = os.clock()
                    if now - LastDodgeTime >= 0.15 then
                        LastDodgeTime = now
                        local backDir = -root.CFrame.LookVector
                        local targetPos = GetSafeWallPosition(root.Position, backDir, 22, ignoreList)
                        root.CFrame = CFrame.new(targetPos) * (root.CFrame - root.CFrame.Position)
                        break
                    end
                end
            end
        end
    end
end)


-- ==========================================
-- 11. "Misc" Tab & Controls
-- ==========================================
local MiscTab = Window:AddTab("Misc", "wrench")
local PerformanceBox = MiscTab:AddLeftGroupbox("Performance & Visuals")
local ServerBox = MiscTab:AddRightGroupbox("Character & Server")

local MiscSettings = {
    BallVisualizer = false,
    Spinbot = false,
    SpinSpeed = 25,
    Fullbright = false
}

-- Left Groupbox: Performance & Ball Visuals
PerformanceBox:AddButton({
    Text = "FPS Booster (Anti-Lag)",
    Func = function()
        local Lighting = game:GetService("Lighting")
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 9e9

        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("BasePart") then
                obj.Material = Enum.Material.SmoothPlastic
                obj.Reflectance = 0
            elseif obj:IsA("Decal") or obj:IsA("Texture") then
                obj.Transparency = 1
            elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then
                obj.Enabled = false
            end
        end

        Library:Notify("FPS Booster applied!", 3)
    end
})

PerformanceBox:AddToggle("FullbrightToggle", {
    Text = "Fullbright",
    Default = false,
    Callback = function(Value)
        MiscSettings.Fullbright = Value
        local Lighting = game:GetService("Lighting")
        if Value then
            Lighting.Brightness = 2
            Lighting.ClockTime = 14
            Lighting.GlobalShadows = false
            Lighting.Ambient = Color3.fromRGB(200, 200, 200)
        else
            Lighting.Brightness = 1
            Lighting.GlobalShadows = true
            Lighting.Ambient = Color3.fromRGB(70, 70, 70)
        end
    end
})

PerformanceBox:AddDivider()

PerformanceBox:AddToggle("BallVisualizerToggle", {
    Text = "Ball Parry Range Circle",
    Default = false,
    Callback = function(Value)
        MiscSettings.BallVisualizer = Value
    end
})

-- Right Groupbox: Character & Server
ServerBox:AddToggle("SpinbotToggle", {
    Text = "Spinbot (Anti-Aim)",
    Default = false,
    Callback = function(Value)
        MiscSettings.Spinbot = Value
    end
})

ServerBox:AddSlider("SpinSpeedSlider", {
    Text = "Spin Speed",
    Default = 25,
    Min = 5,
    Max = 80,
    Rounding = 0,
    Callback = function(Value)
        MiscSettings.SpinSpeed = Value
    end
})

ServerBox:AddDivider()

ServerBox:AddButton({
    Text = "Rejoin Server",
    Func = function()
        local TeleportService = game:GetService("TeleportService")
        TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
    end
})

ServerBox:AddButton({
    Text = "Server Hop (Low Pop)",
    Func = function()
        local HttpService = game:GetService("HttpService")
        local TeleportService = game:GetService("TeleportService")
        local url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100"

        local success, response = pcall(function()
            return HttpService:JSONDecode(game:HttpGet(url))
        end)

        if success and response and response.data then
            for _, server in ipairs(response.data) do
                if server.id ~= game.JobId and server.playing < server.maxPlayers then
                    Library:Notify("Hopping to new server...", 3)
                    TeleportService:TeleportToPlaceInstance(game.PlaceId, server.id, LocalPlayer)
                    return
                end
            end
        end
        Library:Notify("No available servers found.", 3)
    end
})

-- ==========================================
-- 12. Misc Execution Loops (Visualizer & Spinbot)
-- ==========================================
local RangeRing = Instance.new("Part")
RangeRing.Name = "BloxLuauParryRing"
RangeRing.Shape = Enum.PartType.Cylinder
RangeRing.Size = Vector3.new(0.15, 24, 24)
RangeRing.Anchored = true
RangeRing.CanCollide = false
RangeRing.CanQuery = false
RangeRing.Material = Enum.Material.ForceField
RangeRing.Color = LightRed
RangeRing.Transparency = 1
RangeRing.Parent = workspace

RunService.RenderStepped:Connect(function()
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")

    -- Ball Parry Range Circle
    if MiscSettings.BallVisualizer and root then
        RangeRing.Transparency = 0.35
        RangeRing.CFrame = CFrame.new(root.Position.X, root.Position.Y - 2.8, root.Position.Z) * CFrame.Angles(0, 0, math.rad(90))
    else
        RangeRing.Transparency = 1
    end

    -- Spinbot
    if MiscSettings.Spinbot and root then
        root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(MiscSettings.SpinSpeed), 0)
    end
end)


-- ==========================================
-- 13. "Scripts" Tab & External Loaders
-- ==========================================
local ScriptsTab = Window:AddTab("Scripts", "terminal")
local AdminToolsBox = ScriptsTab:AddLeftGroupbox("Admin & Explorer Tools")

AdminToolsBox:AddButton({
    Text = "Infinite Yield",
    Func = function()
        Library:Notify("Loading Infinite Yield...", 3)
        task.spawn(function()
            local ok, err = pcall(function()
                loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))()
            end)
            if not ok then
                Library:Notify("Failed to load Infinite Yield.", 4)
            end
        end)
    end
})

AdminToolsBox:AddButton({
    Text = "Dex Explorer",
    Func = function()
        Library:Notify("Loading Dex Explorer...", 3)
        task.spawn(function()
            local ok, err = pcall(function()
                loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Dex-237996"))()
            end)
            if not ok then
                Library:Notify("Failed to load Dex Explorer.", 4)
            end
        end)
    end
})

-- ==========================================
-- 14. "Settings" Tab (Themes, Configs & Auto-Execute)
-- ==========================================
local ThemeManager = loadstring(game:HttpGet(repo .. "addons/ThemeManager.lua"))()
local SaveManager = loadstring(game:HttpGet(repo .. "addons/SaveManager.lua"))()

local SettingsTab = Window:AddTab("Settings", "settings")
local MenuBox = SettingsTab:AddLeftGroupbox("Menu & Keybinds")

local AutoExecEnabled = false

-- Menu Keybind (PC)
MenuBox:AddLabel("Menu Toggle Key"):AddKeyPicker("MenuKeybind", {
    Default = "RightShift",
    NoUI = true,
    Text = "Menu Keybind"
})
Library.ToggleKeybind = Options.MenuKeybind

-- Custom Cursor & Keybind List toggles
MenuBox:AddToggle("ShowKeybindsToggle", {
    Text = "Show Keybind List",
    Default = false,
    Callback = function(Value)
        Library.KeybindFrame.Visible = Value
    end
})

MenuBox:AddToggle("CustomCursorToggle", {
    Text = "Custom Cursor",
    Default = false,
    Callback = function(Value)
        Library.ShowCustomCursor = Value
    end
})

MenuBox:AddDivider()

-- Auto-Execute on Server Hop / Teleport
MenuBox:AddToggle("AutoExecToggle", {
    Text = "Auto-Execute on Teleport",
    Default = false,
    Callback = function(Value)
        AutoExecEnabled = Value
        if Value then
            local queueFunc = queue_on_teleport or (syn and syn.queue_on_teleport) or (fluxus and fluxus.queue_on_teleport)
            if queueFunc then
                Library:Notify("Auto-Execute enabled for teleports!", 3)
            else
                Library:Notify("Executor does not support queue_on_teleport.", 4)
            end
        end
    end
})

-- Hook teleport event to re-queue script if Auto-Execute is ON
LocalPlayer.OnTeleport:Connect(function()
    if AutoExecEnabled then
        local queueFunc = queue_on_teleport or (syn and syn.queue_on_teleport) or (fluxus and fluxus.queue_on_teleport)
        if queueFunc and _G.BloxLuauSource then
            queueFunc(_G.BloxLuauSource)
        end
    end
end)

MenuBox:AddDivider()

-- Unload Hub Button
MenuBox:AddButton({
    Text = "Unload BloxLuau Hub",
    Func = function()
        Library:Unload()
    end
})

-- ==========================================
-- 13.5. "Credits" Tab (English & Portuguese)
-- ==========================================
local CreditsTab = Window:AddTab("Credits", "user")
local CreditsENBox = CreditsTab:AddLeftGroupbox("Credits & Development (EN)")
local CreditsPTBox = CreditsTab:AddRightGroupbox("Créditos & Desenvolvimento (PT-BR)")

-- English Credits
CreditsENBox:AddLabel("Lead Developer: BloxLuauREVERSE", true)
CreditsENBox:AddDivider()
CreditsENBox:AddLabel(
    "I, BloxLuauREVERSE, literally built everything in this hub from scratch. I reverse-engineered the game folders, discovered all the functions, coded the entire UI, ESP, Combat mechanics, Safe Zone, and Anti-Proximity systems all by myself. BloxLuau didn't help with the coding at all — he refused to help build it and only tried to help once by sending an Auto Parry script, which I turned down because I already had my own working version ready. However, he did help out on the creative side by giving ideas and testing features in-game.",
    true
)

-- Portuguese Credits
CreditsPTBox:AddLabel("Desenvolvedor Principal: BloxLuauREVERSE", true)
CreditsPTBox:AddDivider()
CreditsPTBox:AddLabel(
    "Eu, BloxLuauREVERSE, fiz literalmente tudo neste hub do zero. Descobri todas as pastas e funções do jogo, programei toda a interface, ESP, sistemas de Combat, Safe Zone e Anti-Proximity totalmente sozinho. O BloxLuau não ajudou em nada no código — ele não quis ajudar a fazer e só tentou ajudar uma única vez mandando um Auto Parry, mas eu recusei porque eu já tinha o meu próprio pronto. Mesmo assim, ele ajudou na parte de dar ideias e testar as funções dentro do jogo.",
    true
)

--
========================================
-- 15. ThemeManager & SaveManager Setup
-- ==========================================
ThemeManager:SetLibrary(Library)
SaveManager:SetLibrary(Library)

-- Ignore menu keybind when saving gameplay configs
SaveManager:IgnoreThemeSettings()
SaveManager:SetIgnoreIndexes({"MenuKeybind"})

-- Create folders for BloxLuau configs
ThemeManager:SetFolder("BloxLuauHub")
SaveManager:SetFolder("BloxLuauHub/BladeBall")

-- Build Config Section (Right) and Theme Section (Left)
SaveManager:BuildConfigSection(SettingsTab)
ThemeManager:ApplyToTab(SettingsTab)

-- Set BloxLuau Light Red as the default theme inside ThemeManager
ThemeManager:SetDefaultTheme({
    BackgroundColor = Color3.fromRGB(15, 15, 15),
    MainColor = Color3.fromRGB(22, 22, 22),
    AccentColor = Color3.fromRGB(255, 85, 85),
    OutlineColor = Color3.fromRGB(60, 25, 25),
    FontColor = Color3.fromRGB(255, 255, 255),
})

-- Load saved auto-config if the user set one
SaveManager:LoadAutoloadConfig()

Library:Notify("BloxLuau loaded! Welcome.", 4)

--thanks for using
