_G.BoxFarm = true

local player = game.Players.LocalPlayer
local tweenService = game:GetService("TweenService")
local flySpeed = 120

local TakeBoxPos = Vector3.new(-23.70, 3.50, -456.97)
local DropBoxPos = Vector3.new(49.30, 2.50, -473.44)

local function smoothMove(targetPos)
    local char = player.Character or player.CharacterAdded:Wait()
    local hrp = char:WaitForChild("HumanoidRootPart", 5)
    if not hrp then return end
    
    local distance = (hrp.Position - targetPos).Magnitude
    local duration = distance / flySpeed
    
    local tweenInfo = TweenInfo.new(duration, Enum.EasingStyle.Linear)
    local tween = tweenService:Create(hrp, tweenInfo, {CFrame = CFrame.new(targetPos)})
    tween:Play()
    tween.Completed:Wait()
end

local function forceTrigger()
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("ProximityPrompt") then
            local part = obj.Parent
            if part and part:IsA("BasePart") then
                local char = player.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                if hrp and (part.Position - hrp.Position).Magnitude <= 15 then
                    hrp.Anchored = true
                    
                    obj.RequiresLineOfSight = false
                    obj.MaxActivationDistance = 50
                    
                    task.spawn(function()
                        for i = 1, 5 do
                            fireproximityprompt(obj)
                            obj:InputHoldBegin()
                            task.wait(0.5)
                        end
                        obj:InputHoldEnd()
                    end)
                    
                    task.wait(2.7)
                    hrp.Anchored = false
                    break
                end
            end
        end
    end
end

task.spawn(function()
    while _G.BoxFarm do
        local char = player.Character or player.CharacterAdded:Wait()
        local hrp = char:WaitForChild("HumanoidRootPart", 5)
        
        if hrp then
            smoothMove(TakeBoxPos)
            task.wait(0.5)
            forceTrigger()
            task.wait(0.5)
            
            smoothMove(DropBoxPos)
            task.wait(0.5)
            forceTrigger()
            task.wait(0.5)
        else
            task.wait(1)
        end
    end
end)
