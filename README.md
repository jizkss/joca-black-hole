-- Black Hole
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Workspace = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")

-- Cores do tema Joca Hub
local theme = {
    background = Color3.fromRGB(20, 25, 35),
    header = Color3.fromRGB(30, 40, 55),
    accent = Color3.fromRGB(0, 150, 255),
    accentLight = Color3.fromRGB(100, 200, 255),
    text = Color3.fromRGB(240, 240, 240),
    secondary = Color3.fromRGB(40, 50, 65),
    button = Color3.fromRGB(0, 120, 215),
    buttonHover = Color3.fromRGB(0, 100, 190),
    danger = Color3.fromRGB(220, 80, 80),
    success = Color3.fromRGB(80, 200, 120)
}

-- Variables
local angle = 1
local radius = 0
local angleSpeed = 2
local blackHoleActive = false

-- MAIN GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "JocaHubBlackHole"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 10
ScreenGui.Parent = CoreGui

-- MAIN FRAME
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 300, 0, 200)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -100)
MainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
MainFrame.BackgroundColor3 = theme.background
MainFrame.BackgroundTransparency = 0.05
MainFrame.BorderSizePixel = 0
MainFrame.Visible = true
MainFrame.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Thickness = 2
MainStroke.Color = theme.accent
MainStroke.Parent = MainFrame

-- HEADER
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 50)
Header.Position = UDim2.new(0, 0, 0, 0)
Header.BackgroundColor3 = theme.header
Header.BorderSizePixel = 0
Header.Parent = MainFrame

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 12, 0, 0)
HeaderCorner.Parent = Header

local HeaderGradient = Instance.new("UIGradient")
HeaderGradient.Rotation = 90
HeaderGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, theme.header),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(25, 35, 45))
})
HeaderGradient.Parent = Header

-- Logo do peixe
local logoFrame = Instance.new("Frame")
logoFrame.Parent = Header
logoFrame.Size = UDim2.new(0, 32, 0, 32)
logoFrame.Position = UDim2.new(0, 10, 0, 8)
logoFrame.BackgroundColor3 = theme.accent
logoFrame.BorderSizePixel = 0

local logoCorner = Instance.new("UICorner")
logoCorner.CornerRadius = UDim.new(0, 6)
logoCorner.Parent = logoFrame

local peixeLabel = Instance.new("TextLabel")
peixeLabel.Parent = logoFrame
peixeLabel.Size = UDim2.new(1, 0, 1, 0)
peixeLabel.Text = "🐠"
peixeLabel.Font = Enum.Font.GothamBold
peixeLabel.TextSize = 16
peixeLabel.TextColor3 = theme.text
peixeLabel.BackgroundTransparency = 1

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -50, 1, 0)
Title.Position = UDim2.new(0, 50, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "BLACK HOLE"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 16
Title.TextColor3 = theme.text
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

local Subtitle = Instance.new("TextLabel")
Subtitle.Size = UDim2.new(1, -50, 0, 20)
Subtitle.Position = UDim2.new(0, 50, 0, 25)
Subtitle.BackgroundTransparency = 1
Subtitle.Text = "by Joca Hub - Pulls map objects"
Subtitle.Font = Enum.Font.Gotham
Subtitle.TextSize = 11
Subtitle.TextColor3 = theme.accentLight
Subtitle.TextXAlignment = Enum.TextXAlignment.Left
Subtitle.Parent = Header

-- CLOSE BUTTON
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 26, 0, 26)
closeBtn.Position = UDim2.new(1, -32, 0, 12)
closeBtn.BackgroundColor3 = theme.danger
closeBtn.TextColor3 = theme.text
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 16
closeBtn.Text = "×"
closeBtn.BorderSizePixel = 0
closeBtn.Parent = Header

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(1, 0)
closeCorner.Parent = closeBtn

-- CONTENT
local ContentFrame = Instance.new("Frame")
ContentFrame.Size = UDim2.new(1, -20, 0, 120)
ContentFrame.Position = UDim2.new(0, 10, 0, 60)
ContentFrame.BackgroundTransparency = 1
ContentFrame.Parent = MainFrame

-- Função para criar botões estilizados
local function createStyledButton(parent, position, size, text, color)
    local button = Instance.new("TextButton")
    button.Parent = parent
    button.Position = position
    button.Size = size
    button.Text = text
    button.Font = Enum.Font.GothamBold
    button.TextSize = 14
    button.TextColor3 = theme.text
    button.BackgroundColor3 = color or theme.button
    button.BorderSizePixel = 0
    button.AutoButtonColor = false
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = button
    
    local gradient = Instance.new("UIGradient")
    gradient.Rotation = 90
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, color or theme.button),
        ColorSequenceKeypoint.new(1, theme.buttonHover)
    })
    gradient.Parent = button
    
    -- Efeito hover
    button.MouseEnter:Connect(function()
        TweenService:Create(button, TweenInfo.new(0.2), {
            BackgroundColor3 = theme.buttonHover
        }):Play()
    end)
    
    button.MouseLeave:Connect(function()
        TweenService:Create(button, TweenInfo.new(0.2), {
            BackgroundColor3 = color or theme.button
        }):Play()
    end)
    
    return button
end

-- TOGGLE BLACK HOLE BUTTON
local toggleBtn = createStyledButton(ContentFrame, UDim2.new(0, 0, 0, 0), UDim2.new(1, 0, 0, 50), "Active", theme.button)

local toggleStroke = Instance.new("UIStroke")
toggleStroke.Thickness = 2
toggleStroke.Color = theme.accent
toggleStroke.Parent = toggleBtn

-- STATUS LABEL
local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 20)
statusLabel.Position = UDim2.new(0, 0, 0, 60)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Status: Inactive"
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 12
statusLabel.TextColor3 = theme.accentLight
statusLabel.Parent = ContentFrame

-- INFO LABEL
local infoLabel = Instance.new("TextLabel")
infoLabel.Size = UDim2.new(1, 0, 0, 20)
infoLabel.Position = UDim2.new(0, 0, 0, 80)
infoLabel.BackgroundTransparency = 1
infoLabel.Text = "Pulls all unanchored objects to you"
infoLabel.Font = Enum.Font.Gotham
infoLabel.TextSize = 11
infoLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
infoLabel.Parent = ContentFrame

-- MENU TOGGLE BUTTON
local menuToggleBtn = Instance.new("TextButton")
menuToggleBtn.Size = UDim2.new(0, 50, 0, 50)
menuToggleBtn.Position = UDim2.new(1, -60, 0, 20)
menuToggleBtn.AnchorPoint = Vector2.new(1, 0)
menuToggleBtn.BackgroundColor3 = theme.accent
menuToggleBtn.TextColor3 = theme.text
menuToggleBtn.Font = Enum.Font.GothamBold
menuToggleBtn.TextSize = 20
menuToggleBtn.Text = "🐠"
menuToggleBtn.Visible = false
menuToggleBtn.BorderSizePixel = 0
menuToggleBtn.Parent = ScreenGui

local menuToggleCorner = Instance.new("UICorner")
menuToggleCorner.CornerRadius = UDim.new(1, 0)
menuToggleCorner.Parent = menuToggleBtn

local menuToggleGradient = Instance.new("UIGradient")
menuToggleGradient.Rotation = 45
menuToggleGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, theme.accent),
    ColorSequenceKeypoint.new(1, theme.accentLight)
})
menuToggleGradient.Parent = menuToggleBtn

-- BLACK HOLE FUNCTIONS
local function setupPlayer()
    local character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

    local Folder = Instance.new("Folder", Workspace)
    Folder.Name = "JocaHubBlackHole"
    local Part = Instance.new("Part", Folder)
    local Attachment1 = Instance.new("Attachment", Part)
    Part.Anchored = true
    Part.CanCollide = false
    Part.Transparency = 1

    return humanoidRootPart, Attachment1
end

local humanoidRootPart, Attachment1 = setupPlayer()

if not getgenv().Network then
    getgenv().Network = {
        BaseParts = {},
        Velocity = Vector3.new(14.46262424, 14.46262424, 14.46262424)
    }

    Network.RetainPart = function(part)
        if typeof(part) == "Instance" and part:IsA("BasePart") and part:IsDescendantOf(Workspace) then
            table.insert(Network.BaseParts, part)
            part.CustomPhysicalProperties = PhysicalProperties.new(0, 0, 0, 0, 0)
            part.CanCollide = false
        end
    end

    local function EnablePartControl()
        LocalPlayer.ReplicationFocus = Workspace
        RunService.Heartbeat:Connect(function()
            sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)
            for _, part in pairs(Network.BaseParts) do
                if part:IsDescendantOf(Workspace) then
                    part.Velocity = Network.Velocity
                end
            end
        end)
    end

    EnablePartControl()
end

local function ForcePart(v)
    if v:IsA("Part") and not v.Anchored and not v.Parent:FindFirstChild("Humanoid") and not v.Parent:FindFirstChild("Head") and v.Name ~= "Handle" then
        for _, x in next, v:GetChildren() do
            if x:IsA("BodyAngularVelocity") or x:IsA("BodyForce") or x:IsA("BodyGyro") or x:IsA("BodyPosition") or x:IsA("BodyThrust") or x:IsA("BodyVelocity") or x:IsA("RocketPropulsion") then
                x:Destroy()
            end
        end
        if v:FindFirstChild("Attachment") then
            v:FindFirstChild("Attachment"):Destroy()
        end
        if v:FindFirstChild("AlignPosition") then
            v:FindFirstChild("AlignPosition"):Destroy()
        end
        if v:FindFirstChild("Torque") then
            v:FindFirstChild("Torque"):Destroy()
        end
        v.CanCollide = false
        
        local Torque = Instance.new("Torque", v)
        Torque.Torque = Vector3.new(1000000, 1000000, 1000000)
        local AlignPosition = Instance.new("AlignPosition", v)
        local Attachment2 = Instance.new("Attachment", v)
        Torque.Attachment0 = Attachment2
        AlignPosition.MaxForce = math.huge
        AlignPosition.MaxVelocity = math.huge
        AlignPosition.Responsiveness = 500
        AlignPosition.Attachment0 = Attachment2
        AlignPosition.Attachment1 = Attachment1
    end
end

local function toggleBlackHole()
    blackHoleActive = not blackHoleActive
    
    if blackHoleActive then
        toggleBtn.Text = "Deactive"
        toggleBtn.BackgroundColor3 = theme.success
        statusLabel.Text = "Status: Active"
        
        for _, v in next, Workspace:GetDescendants() do
            ForcePart(v)
        end

        Workspace.DescendantAdded:Connect(function(v)
            if blackHoleActive then
                ForcePart(v)
            end
        end)

        spawn(function()
            while blackHoleActive and RunService.RenderStepped:Wait() do
                angle = angle + math.rad(angleSpeed)
                local offsetX = math.cos(angle) * radius
                local offsetZ = math.sin(angle) * radius
                Attachment1.WorldCFrame = humanoidRootPart.CFrame * CFrame.new(offsetX, 0, offsetZ)
            end
        end)
    else
        toggleBtn.Text = "Active"
        toggleBtn.BackgroundColor3 = theme.button
        statusLabel.Text = "Status: Inactive"
        Attachment1.WorldCFrame = CFrame.new(0, -1000, 0)
    end
end

-- INTERFACE CONTROLS
closeBtn.MouseButton1Click:Connect(function()
    TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
        Position = UDim2.new(0.5, -150, 0, -200)
    }):Play()
    task.wait(0.3)
    MainFrame.Visible = false
    menuToggleBtn.Visible = true
end)

menuToggleBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
    menuToggleBtn.Visible = false
    MainFrame.Position = UDim2.new(0.5, -150, 0, -200)
    TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
        Position = UDim2.new(0.5, -150, 0.5, -100)
    }):Play()
end)

toggleBtn.MouseButton1Click:Connect(function()
    toggleBlackHole()
end)

-- DRAG AND DROP
MainFrame.Active = true
MainFrame.Draggable = true

-- Efeitos de sombra
local shadow = Instance.new("ImageLabel")
shadow.Parent = MainFrame
shadow.BackgroundTransparency = 1
shadow.Size = UDim2.new(1, 24, 1, 24)
shadow.Position = UDim2.new(0, -12, 0, -12)
shadow.Image = "rbxassetid://1316045217"
shadow.ImageColor3 = Color3.new(0, 0, 0)
shadow.ImageTransparency = 0.8
shadow.ScaleType = Enum.ScaleType.Slice
shadow.SliceCenter = Rect.new(10, 10, 118, 118)
shadow.ZIndex = -1

-- HOVER EFFECTS
closeBtn.MouseEnter:Connect(function()
    TweenService:Create(closeBtn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 100, 100)}):Play()
end)

closeBtn.MouseLeave:Connect(function()
    TweenService:Create(closeBtn, TweenInfo.new(0.2), {BackgroundColor3 = theme.danger}):Play()
end)

menuToggleBtn.MouseEnter:Connect(function()
    TweenService:Create(menuToggleBtn, TweenInfo.new(0.2), {
        BackgroundColor3 = theme.accentLight,
        Size = UDim2.new(0, 55, 0, 55)
    }):Play()
end)

menuToggleBtn.MouseLeave:Connect(function()
    TweenService:Create(menuToggleBtn, TweenInfo.new(0.2), {
        BackgroundColor3 = theme.accent,
        Size = UDim2.new(0, 50, 0, 50)
    }):Play()
end)

-- RECONNECT WHEN CHARACTER DIES
LocalPlayer.CharacterAdded:Connect(function()
    humanoidRootPart, Attachment1 = setupPlayer()
    if blackHoleActive then
        toggleBlackHole()
        task.wait(0.5)
        toggleBlackHole()
    end
end)
