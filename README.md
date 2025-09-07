# Lucas666
mountbatu 
print ("Hello, World!")

local checkpoints = {}
for i = 1, 21 do
    table.insert(checkpoints, workspace:FindFirstChild("Checkpoint" .. tostring(i)))
end

local puncak = workspace:FindFirstChild("Puncak")

local function teleportToCheckpoint(checkpointNumber)
    local player = game.Players.LocalPlayer
    local character = player.Character
    local humanoidRootPart = character:WaitForChild("HumanoidRootPart")
    
    if checkpointNumber >= 1 and checkpointNumber <= #checkpoints then
        humanoidRootPart.CFrame = checkpoints[checkpointNumber].CFrame
    elseif checkpointNumber == #checkpoints + 1 then
        humanoidRootPart.CFrame = puncak.CFrame
    else
        warn("Checkpoint tidak ditemukan")
    end
end

local function wallHack()
    for _, object in pairs(workspace:GetDescendants()) do
        if object:IsA("BasePart") then
            object.Transparency = 0.5
            object.CanCollide = false
        end
    end
end
