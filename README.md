-- Script Hiper Completo Blox Fruits (Exemplo Avançado)
-- Inclui Auto Farm, Auto Buy, Auto Race, Auto Equip, e mais

-- Configurações personalizáveis
local config = {
    autoFarm = true,
    autoBuyWeapons = true,
    autoBuyHaki = true,
    autoRace = true,
    autoFruitSniping = true,
    fruitToPick = {"Dragon-Dragon", "Leopard-Leopard", "Venom-Venom"},
    raceChoice = "Human",
    tweenSpeed = 350, -- Velocidade do teleporte
    fpsBoost = true,
    autoUpgradeWeapons = true
}

-- Referências de serviços essenciais
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()

-- Função para dar tween (teleporte suave)
local function tweenTo(position)
    local humanoidRootPart = Character:WaitForChild("HumanoidRootPart")
    local tweenInfo = TweenInfo.new(config.tweenSpeed / 100, Enum.EasingStyle.Linear)
    local tween = TweenService:Create(humanoidRootPart, tweenInfo, {CFrame = CFrame.new(position)})
    tween:Play()
    tween.Completed:Wait()
end

-- Auto Farm: caça chefes automaticamente com teleport e ataque
local function autoFarmBosses()
    for _, boss in pairs(workspace.Bosses:GetChildren()) do
        if boss:FindFirstChild("HumanoidRootPart") and boss.Humanoid.Health > 0 then
            tweenTo(boss.HumanoidRootPart.Position)
            -- Executar ataque no boss
            ReplicatedStorage.Remotes.Combat:FireServer("Attack") -- exemplo de ataque, ajustar conforme remoto do jogo
            wait(1)
        end
    end
end

-- Função para comprar armas automaticamente
local function autoBuyWeapons()
    if config.autoBuyWeapons then
        ReplicatedStorage.Remotes.ShopBuy:FireServer("Weapons")
    end
end

-- Função para comprar haki automaticamente
local function autoBuyHaki()
    if config.autoBuyHaki then
        ReplicatedStorage.Remotes.ShopBuy:FireServer("Haki")
    end
end

-- Auto escolher raça
local function autoChooseRace()
    if config.autoRace then
        ReplicatedStorage.Remotes.SelectRace:FireServer(config.raceChoice)
    end
end

-- Auto pegar fruta com sniping
local function autoFruitSniping()
    for _, fruit in pairs(workspace.Fruits:GetChildren()) do
        if table.find(config.fruitToPick, fruit.Name) then
            tweenTo(fruit.Position)
            ReplicatedStorage.Remotes.PickFruit:FireServer(fruit)
            break
        end
    end
end

-- Função para aplicar boost FPS (exemplo: esconder efeitos visuais)
local function boostFPS()
    if config.fpsBoost then
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("ParticleEmitter") or obj:IsA("Trail") then
                obj.Enabled = false
            end
        end
    end
end

-- Executa as funções principais do script num loop
while wait(1) do
    if config.autoFarm then autoFarmBosses() end
    if config.autoBuyWeapons then autoBuyWeapons() end
    if config.autoBuyHaki then autoBuyHaki() end
    if config.autoRace then autoChooseRace() end
    if config.autoFruitSniping then autoFruitSniping() end
    boostFPS()
end
