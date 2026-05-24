--[[
    Interface Moderna para Level Bound
    By: Assistente IA
    Tema: Fantasia Premium
--]]

-- Services
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

-- Variáveis do jogador (simuladas - substitua pelos valores reais do seu jogo)
local playerData = {
    Level = 1,
    XP = 0,
    MaxXP = 100,
    Gold = 0,
    Happiness = 50, -- Felicidade (0-100)
    Status = "Ativo"
}

-- Variáveis das dungeons
local dungeons = {
    { Name = "Floresta Sombria", Level = 1, Chests = { "Comum", "Comum", "Raro" } },
    { Name = "Caverna do Dragão", Level = 5, Chests = { "Raro", "Épico", "Lendário" } },
    { Name = "Templo Antigo", Level = 10, Chests = { "Épico", "Lendário", "Mítico" } }
}

-- Configurações da interface
local settings = {
    UIVisible = true,
    KillAuraEnabled = false,
    KillAuraRange = 30,
    BlurIntensity = 12
}

-- Criação da ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "LevelBoundUI"
screenGui.Parent = CoreGui
screenGui.ResetOnSpawn = false

-- Efeito blur
local blurEffect = Instance.new("BlurEffect")
blurEffect.Size = settings.BlurIntensity
blurEffect.Parent = Lighting

-- Frame principal (com gradiente e bordas arredondadas)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 400, 0, 600)
mainFrame.Position = UDim2.new(0.5, -200, 0.5, -300)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 20, 35)
mainFrame.BackgroundTransparency = 0.05
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

-- Sombra
local shadow = Instance.new("Frame")
shadow.Name = "Shadow"
shadow.Size = UDim2.new(1, 10, 1, 10)
shadow.Position = UDim2.new(0, -5, 0, -5)
shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
shadow.BackgroundTransparency = 0.7
shadow.BorderSizePixel = 0
shadow.Parent = mainFrame

-- Borda arredondada com gradient
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 20)
corner.Parent = mainFrame

local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(45, 35, 60)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(30, 25, 45))
})
gradient.Parent = mainFrame

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 60)
title.Position = UDim2.new(0, 0, 0, 0)
title.BackgroundTransparency = 1
title.Text = "LEVEL BOUND"
title.TextColor3 = Color3.fromRGB(255, 215, 100)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.Parent = mainFrame

-- Botão fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 40, 0, 40)
closeBtn.Position = UDim2.new(1, -50, 0, 10)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 70, 70)
closeBtn.BackgroundTransparency = 0.3
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextScaled = true
closeBtn.Font = Enum.Font.GothamBold
closeBtn.Parent = mainFrame

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(1, 0)
closeCorner.Parent = closeBtn

-- Painel de informações do jogador (estilo card)
local playerPanel = Instance.new("Frame")
playerPanel.Size = UDim2.new(0.9, 0, 0, 120)
playerPanel.Position = UDim2.new(0.05, 0, 0.12, 0)
playerPanel.BackgroundColor3 = Color3.fromRGB(40, 35, 55)
playerPanel.BackgroundTransparency = 0.4
playerPanel.BorderSizePixel = 0
playerPanel.Parent = mainFrame

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 15)
panelCorner.Parent = playerPanel

-- Ícones e textos do jogador
local levelText = Instance.new("TextLabel")
levelText.Size = UDim2.new(0.33, 0, 1, 0)
levelText.Position = UDim2.new(0, 5, 0, 0)
levelText.BackgroundTransparency = 1
levelText.Text = "Nível: 1"
levelText.TextColor3 = Color3.fromRGB(255, 200, 100)
levelText.TextSize = 18
levelText.Font = Enum.Font.GothamSemibold
levelText.TextXAlignment = Enum.TextXAlignment.Left
levelText.Parent = playerPanel

local xpText = Instance.new("TextLabel")
xpText.Size = UDim2.new(0.33, 0, 1, 0)
xpText.Position = UDim2.new(0.34, 0, 0, 0)
xpText.BackgroundTransparency = 1
xpText.Text = "XP: 0/100"
xpText.TextColor3 = Color3.fromRGB(100, 200, 255)
xpText.TextSize = 18
xpText.Font = Enum.Font.GothamSemibold
xpText.TextXAlignment = Enum.TextXAlignment.Left
xpText.Parent = playerPanel

local goldText = Instance.new("TextLabel")
goldText.Size = UDim2.new(0.33, 0, 1, 0)
goldText.Position = UDim2.new(0.67, 0, 0, 0)
goldText.BackgroundTransparency = 1
goldText.Text = "Ouro: 0"
goldText.TextColor3 = Color3.fromRGB(255, 215, 0)
goldText.TextSize = 18
goldText.Font = Enum.Font.GothamSemibold
goldText.TextXAlignment = Enum.TextXAlignment.Left
goldText.Parent = playerPanel

local statusText = Instance.new("TextLabel")
statusText.Size = UDim2.new(1, 0, 0, 25)
statusText.Position = UDim2.new(0, 5, 1, -30)
statusText.BackgroundTransparency = 1
statusText.Text = "Status: Ativo"
statusText.TextColor3 = Color3.fromRGB(100, 255, 100)
statusText.TextSize = 14
statusText.Font = Enum.Font.Gotham
statusText.TextXAlignment = Enum.TextXAlignment.Left
statusText.Parent = playerPanel

-- Barra de felicidade
local happinessFrame = Instance.new("Frame")
happinessFrame.Size = UDim2.new(0, 0, 0, 20)
happinessFrame.Position = UDim2.new(0.05, 0, 0.28, 0)
happinessFrame.BackgroundColor3 = Color3.fromRGB(60, 50, 70)
happinessFrame.BackgroundTransparency = 0.3
happinessFrame.BorderSizePixel = 0
happinessFrame.Parent = mainFrame

local happinessCorner = Instance.new("UICorner")
happinessCorner.CornerRadius = UDim.new(1, 0)
happinessCorner.Parent = happinessFrame

local happinessFill = Instance.new("Frame")
happinessFill.Size = UDim2.new(0.5, 0, 1, 0)
happinessFill.BackgroundColor3 = Color3.fromRGB(255, 100, 150)
happinessFill.BorderSizePixel = 0
happinessFill.Parent = happinessFrame

local happinessFillCorner = Instance.new("UICorner")
happinessFillCorner.CornerRadius = UDim.new(1, 0)
happinessFillCorner.Parent = happinessFill

local happinessText = Instance.new("TextLabel")
happinessText.Size = UDim2.new(0.3, 0, 1, 0)
happinessText.Position = UDim2.new(0.35, 0, 0, 0)
happinessText.BackgroundTransparency = 1
happinessText.Text = "😊 Felicidade: 50%"
happinessText.TextColor3 = Color3.fromRGB(255, 255, 255)
happinessText.TextSize = 14
happinessText.Font = Enum.Font.Gotham
happinessText.Parent = happinessFrame

-- Slider para ajustar felicidade
local happinessSlider = Instance.new("Frame")
happinessSlider.Size = UDim2.new(0.6, 0, 0, 30)
happinessSlider.Position = UDim2.new(0.05, 0, 0.33, 0)
happinessSlider.BackgroundColor3 = Color3.fromRGB(50, 45, 65)
happinessSlider.BackgroundTransparency = 0.3
happinessSlider.BorderSizePixel = 0
happinessSlider.Parent = mainFrame

local sliderCorner = Instance.new("UICorner")
sliderCorner.CornerRadius = UDim.new(1, 0)
sliderCorner.Parent = happinessSlider

local sliderFill = Instance.new("Frame")
sliderFill.Size = UDim2.new(0, 0, 1, 0)
sliderFill.BackgroundColor3 = Color3.fromRGB(255, 150, 100)
sliderFill.BorderSizePixel = 0
sliderFill.Parent = happinessSlider

local sliderFillCorner = Instance.new("UICorner")
sliderFillCorner.CornerRadius = UDim.new(1, 0)
sliderFillCorner.Parent = sliderFill

local sliderButton = Instance.new("TextButton")
sliderButton.Size = UDim2.new(0, 20, 0, 40)
sliderButton.Position = UDim2.new(0, -10, -0.15, 0)
sliderButton.BackgroundColor3 = Color3.fromRGB(255, 180, 100)
sliderButton.Text = ""
sliderButton.BorderSizePixel = 0
sliderButton.Parent = happinessSlider

local sliderBtnCorner = Instance.new("UICorner")
sliderBtnCorner.CornerRadius = UDim.new(1, 0)
sliderBtnCorner.Parent = sliderButton

-- Função do slider
local function updateHappiness(value)
    local percent = math.clamp(value / happinessSlider.AbsoluteSize.X, 0, 1)
    playerData.Happiness = math.floor(percent * 100)
    happinessFill.Size = UDim2.new(percent, 0, 1, 0)
    happinessText.Text = string.format("😊 Felicidade: %d%%", playerData.Happiness)
    sliderFill.Size = UDim2.new(percent, 0, 1, 0)
end

local dragging = false
sliderButton.MouseButton1Down:Connect(function()
    dragging = true
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local mousePos = UserInputService:GetMouseLocation()
        local sliderPos = happinessSlider.AbsolutePosition.X
        local newX = math.clamp(mousePos.X - sliderPos, 0, happinessSlider.AbsoluteSize.X)
        updateHappiness(newX)
    end
end)

-- Botão Kill Aura
local killAuraBtn = Instance.new("TextButton")
killAuraBtn.Size = UDim2.new(0.28, 0, 0, 45)
killAuraBtn.Position = UDim2.new(0.05, 0, 0.4, 0)
killAuraBtn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
killAuraBtn.Text = "⚔️ Kill Aura OFF"
killAuraBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
killAuraBtn.TextSize = 14
killAuraBtn.Font = Enum.Font.GothamBold
killAuraBtn.Parent = mainFrame

local killCorner = Instance.new("UICorner")
killCorner.CornerRadius = UDim.new(0, 10)
killCorner.Parent = killAuraBtn

-- Kill Aura funcionamento
local function getNearestEnemy()
    local maxRange = settings.KillAuraRange
    local nearest = nil
    local shortestDist = maxRange + 1
    
    for _, otherPlayer in pairs(Players:GetPlayers()) do
        if otherPlayer ~= player and otherPlayer.Character and otherPlayer.Character:FindFirstChild("Humanoid") then
            local otherHumanoid = otherPlayer.Character.Humanoid
            if otherHumanoid.Health > 0 then
                local distance = (character.HumanoidRootPart.Position - otherPlayer.Character.HumanoidRootPart.Position).Magnitude
                if distance < shortestDist then
                    shortestDist = distance
                    nearest = otherPlayer.Character
                end
            end
        end
    end
    return nearest, shortestDist
end

RunService.Heartbeat:Connect(function()
    if settings.KillAuraEnabled then
        local enemy, dist = getNearestEnemy()
        if enemy and dist <= settings.KillAuraRange then
            -- Simulação de dano (substitua pela lógica real do seu jogo)
            local humanoidEnemy = enemy:FindFirstChild("Humanoid")
            if humanoidEnemy then
                humanoidEnemy.Health = 0
            end
        end
    end
end)

killAuraBtn.MouseButton1Click:Connect(function()
    settings.KillAuraEnabled = not settings.KillAuraEnabled
    killAuraBtn.BackgroundColor3 = settings.KillAuraEnabled and Color3.fromRGB(40, 180, 40) or Color3.fromRGB(180, 40, 40)
    killAuraBtn.Text = settings.KillAuraEnabled and "⚔️ Kill Aura ON" or "⚔️ Kill Aura OFF"
    
    -- Animação
    local tween = TweenService:Create(killAuraBtn, TweenInfo.new(0.2, Enum.EasingStyle.Back), { Size = UDim2.new(0.3, 0, 0, 45) })
    tween:Play()
    tween.Completed:Wait()
    TweenService:Create(killAuraBtn, TweenInfo.new(0.1), { Size = UDim2.new(0.28, 0, 0, 45) }):Play()
end)

-- Slider de range do Kill Aura
local rangeSlider = Instance.new("Frame")
rangeSlider.Size = UDim2.new(0.6, 0, 0, 25)
rangeSlider.Position = UDim2.new(0.05, 0, 0.47, 0)
rangeSlider.BackgroundColor3 = Color3.fromRGB(50, 45, 65)
rangeSlider.BackgroundTransparency = 0.3
rangeSlider.BorderSizePixel = 0
rangeSlider.Parent = mainFrame

local rangeCorner = Instance.new("UICorner")
rangeCorner.CornerRadius = UDim.new(1, 0)
rangeCorner.Parent = rangeSlider

local rangeFill = Instance.new("Frame")
rangeFill.Size = UDim2.new(0.5, 0, 1, 0)
rangeFill.BackgroundColor3 = Color3.fromRGB(100, 150, 255)
rangeFill.BorderSizePixel = 0
rangeFill.Parent = rangeSlider

local rangeFillCorner = Instance.new("UICorner")
rangeFillCorner.CornerRadius = UDim.new(1, 0)
rangeFillCorner.Parent = rangeFill

local rangeButton = Instance.new("TextButton")
rangeButton.Size = UDim2.new(0, 20, 0, 35)
rangeButton.Position = UDim2.new(0.5, -10, -0.2, 0)
rangeButton.BackgroundColor3 = Color3.fromRGB(150, 200, 255)
rangeButton.Text = ""
rangeButton.BorderSizePixel = 0
rangeButton.Parent = rangeSlider

local rangeBtnCorner = Instance.new("UICorner")
rangeBtnCorner.CornerRadius = UDim.new(1, 0)
rangeBtnCorner.Parent = rangeButton

local rangeValueText = Instance.new("TextLabel")
rangeValueText.Size = UDim2.new(0.3, 0, 1, 0)
rangeValueText.Position = UDim2.new(0.65, 0, 0, 0)
rangeValueText.BackgroundTransparency = 1
rangeValueText.Text = "30"
rangeValueText.TextColor3 = Color3.fromRGB(200, 200, 255)
rangeValueText.TextSize = 14
rangeValueText.Font = Enum.Font.Gotham
rangeValueText.Parent = rangeSlider

local draggingRange = false
rangeButton.MouseButton1Down:Connect(function()
    draggingRange = true
end)

UserService = UserInputService
UserService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        draggingRange = false
    end
end)

UserService.InputChanged:Connect(function(input)
    if draggingRange and input.UserInputType == Enum.UserInputType.MouseMovement then
        local mousePos = UserService:GetMouseLocation()
        local sliderPos = rangeSlider.AbsolutePosition.X
        local percent = math.clamp((mousePos.X - sliderPos) / rangeSlider.AbsoluteSize.X, 0, 1)
        settings.KillAuraRange = math.floor(percent * 50) + 5
        rangeFill.Size = UDim2.new(percent, 0, 1, 0)
        rangeButton.Position = UDim2.new(percent, -10, -0.2, 0)
        rangeValueText.Text = tostring(settings.KillAuraRange)
    end
end)

-- Painel de Dungeons
local dungeonTitle = Instance.new("TextLabel")
dungeonTitle.Size = UDim2.new(0.9, 0, 0, 30)
dungeonTitle.Position = UDim2.new(0.05, 0, 0.53, 0)
dungeonTitle.BackgroundTransparency = 1
dungeonTitle.Text = "🏰 Dungeons Disponíveis"
dungeonTitle.TextColor3 = Color3.fromRGB(255, 200, 100)
dungeonTitle.TextSize = 16
dungeonTitle.Font = Enum.Font.GothamBold
dungeonTitle.TextXAlignment = Enum.TextXAlignment.Left
dungeonTitle.Parent = mainFrame

local dungeonList = Instance.new("ScrollingFrame")
dungeonList.Size = UDim2.new(0.9, 0, 0, 130)
dungeonList.Position = UDim2.new(0.05, 0, 0.59, 0)
dungeonList.BackgroundColor3 = Color3.fromRGB(35, 30, 50)
dungeonList.BackgroundTransparency = 0.3
dungeonList.BorderSizePixel = 0
dungeonList.CanvasSize = UDim2.new(0, 0, 0, 250)
dungeonList.ScrollBarThickness = 5
dungeonList.Parent = mainFrame

local dungeonCorner = Instance.new("UICorner")
dungeonCorner.CornerRadius = UDim.new(0, 10)
dungeonCorner.Parent = dungeonList

-- Preencher dungeons
local chestColors = {
    Comum = Color3.fromRGB(150, 150, 150),
    Raro = Color3.fromRGB(50, 150, 255),
    Épico = Color3.fromRGB(170, 50, 255),
    Lendário = Color3.fromRGB(255, 150, 50),
    Mítico = Color3.fromRGB(255, 50, 150)
}

for i, dungeon in ipairs(dungeons) do
    local dungeonFrame = Instance.new("Frame")
    dungeonFrame.Size = UDim2.new(1, -10, 0, 60)
    dungeonFrame.Position = UDim2.new(0, 5, 0, (i-1)*65)
    dungeonFrame.BackgroundColor3 = Color3.fromRGB(50, 45, 70)
    dungeonFrame.BackgroundTransparency = 0.2
    dungeonFrame.BorderSizePixel = 0
    dungeonFrame.Parent = dungeonList
    
    local dCorner = Instance.new("UICorner")
    dCorner.CornerRadius = UDim.new(0, 8)
    dCorner.Parent = dungeonFrame
    
    local dungeonName = Instance.new("TextLabel")
    dungeonName.Size = UDim2.new(0.5, 0, 0.5, 0)
    dungeonName.Position = UDim2.new(0, 5, 0, 0)
    dungeonName.BackgroundTransparency = 1
    dungeonName.Text = dungeon.Name
    dungeonName.TextColor3 = Color3.fromRGB(255, 220, 150)
    dungeonName.TextSize = 14
    dungeonName.Font = Enum.Font.GothamBold
    dungeonName.TextXAlignment = Enum.TextXAlignment.Left
    dungeonName.Parent = dungeonFrame
    
    local dungeonLevel = Instance.new("TextLabel")
    dungeonLevel.Size = UDim2.new(0.3, 0, 0.5, 0)
    dungeonLevel.Position = UDim2.new(0, 5, 0.5, 0)
    dungeonLevel.BackgroundTransparency = 1
    dungeonLevel.Text = "Nível " .. dungeon.Level
    dungeonLevel.TextColor3 = Color3.fromRGB(150, 150, 200)
    dungeonLevel.TextSize = 12
    dungeonLevel.Font = Enum.Font.Gotham
    dungeonLevel.TextXAlignment = Enum.TextXAlignment.Left
    dungeonLevel.Parent = dungeonFrame
    
    -- Indicadores de baús
    local chestContainer = Instance.new("Frame")
    chestContainer.Size = UDim2.new(0.45, 0, 1, 0)
    chestContainer.Position = UDim2.new(0.55, 0, 0, 0)
    chestContainer.BackgroundTransparency = 1
    chestContainer.Parent = dungeonFrame
    
    for j, chestType in ipairs(dungeon.Chests) do
        local chestIcon = Instance.new("Frame")
        chestIcon.Size = UDim2.new(0.3, 0, 0.6, 0)
        chestIcon.Position = UDim2.new((j-1)*0.35, 0, 0.2, 0)
        chestIcon.BackgroundColor3 = chestColors[chestType]
        chestIcon.BorderSizePixel = 0
        chestIcon.Parent = chestContainer
        
        local chestCorner = Instance.new("UICorner")
        chestCorner.CornerRadius = UDim.new(0, 5)
        chestCorner.Parent = chestIcon
        
        local chestLabel = Instance.new("TextLabel")
        chestLabel.Size = UDim2.new(1, 0, 0.4, 0)
        chestLabel.Position = UDim2.new(0, 0, 1, -15)
        chestLabel.BackgroundTransparency = 1
        chestLabel.Text = chestType
        chestLabel.TextColor3 = chestColors[chestType]
        chestLabel.TextSize = 10
        chestLabel.Font = Enum.Font.GothamBold
        chestLabel.Parent = chestIcon
    end
end

-- Botão toggle da UI
local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0, 50, 0, 50)
toggleButton.Position = UDim2.new(0, 10, 0.85, 0)
toggleButton.BackgroundColor3 = Color3.fromRGB(200, 150, 50)
toggleButton.Text = "☰"
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.TextSize = 30
toggleButton.Font = Enum.Font.GothamBold
toggleButton.Parent = screenGui

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(1, 0)
toggleCorner.Parent = toggleButton

toggleButton.MouseButton1Click:Connect(function()
    settings.UIVisible = not settings.UIVisible
    mainFrame.Visible = settings.UIVisible
    blurEffect.Enabled = settings.UIVisible
    
    local tween = TweenService:Create(toggleButton, TweenInfo.new(0.2, Enum.EasingStyle.Back), { Size = UDim2.new(0, 60, 0, 60) })
    tween:Play()
    tween.Completed:Wait()
    TweenService:Create(toggleButton, TweenInfo.new(0.1), { Size = UDim2.new(0, 50, 0, 50) }):Play()
end)

-- Fechar janela
closeBtn.MouseButton1Click:Connect(function()
    settings.UIVisible = false
    mainFrame.Visible = false
    blurEffect.Enabled = false
end)

-- Atualizar informações periódicamente
spawn(function()
    while true do
        wait(2)
        -- Simular ganho de XP
        playerData.XP = playerData.XP + 5
        if playerData.XP >= playerData.MaxXP then
            playerData.XP = playerData.XP - playerData.MaxXP
            playerData.Level = playerData.Level + 1
            playerData.MaxXP = playerData.MaxXP + 25
        end
        
        -- Atualizar UI
        levelText.Text = "Nível: " .. playerData.Level
        xpText.Text = string.format("XP: %d/%d", playerData.XP, playerData.MaxXP)
        goldText.Text = "Ouro: " .. playerData.Gold
    end
end)

-- Efeito de brilho no título
spawn(function()
    while true do
        for i = 0.5, 1, 0.05 do
            wait(0.05)
            title.TextColor3 = Color3.fromRGB(255, 150 + i*100, 100)
        end
        for i = 1, 0.5, -0.05 do
            wait(0.05)
            title.TextColor3 = Color3.fromRGB(255, 150 + i*100, 100)
        end
    end
end)

-- Ajuste para mobile
if UserInputService.TouchEnabled then
    toggleButton.Size = UDim2.new(0, 70, 0, 70)
    mainFrame.Size = UDim2.new(0, 350, 0, 550)
    mainFrame.Position = UDim2.new(0.5, -175, 0.5, -275)
end

print("Interface Level Bound carregada com sucesso!")
