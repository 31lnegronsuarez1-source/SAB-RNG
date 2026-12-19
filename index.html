
-- SAB RNG | SINGLE COLOR PREDICTOR
-- 4 results per roll / 6 possible colors

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local colors = {
    Purple = Color3.fromRGB(165, 95, 255),
    Green = Color3.fromRGB(75, 210, 120),
    Yellow = Color3.fromRGB(255, 210, 65),
    Blue = Color3.fromRGB(65, 145, 255),
    Red = Color3.fromRGB(245, 75, 85),
    Orange = Color3.fromRGB(255, 145, 55)
}

local names = {
    "Purple", "Green", "Yellow",
    "Blue", "Red", "Orange"
}

local history = {}
local currentRoll = {}
local prediction = nil

local gui = Instance.new("ScreenGui")
gui.Name = "SABSinglePredictor"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(310, 300)
main.Position = UDim2.new(0.5, -155, 0.5, -150)
main.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner", main).CornerRadius =
    UDim.new(0, 10)

local function label(text, y, size, color)
    local obj = Instance.new("TextLabel")
    obj.BackgroundTransparency = 1
    obj.Position = UDim2.fromOffset(10, y)
    obj.Size = UDim2.new(1, -20, 0, size)
    obj.Text = text
    obj.TextColor3 = color or Color3.new(1,1,1)
    obj.Font = Enum.Font.GothamBold
    obj.TextSize = 14
    obj.Parent = main
    return obj
end

label("SAB RNG / COLOR PREDICTOR", 10, 25,
    Color3.fromRGB(190,145,255))

local predictionLabel = label(
    "WAITING FOR DATA", 48, 65,
    Color3.fromRGB(190,190,200)
)
predictionLabel.TextSize = 25

label("CURRENT ROLL - 4 COLORS", 120, 22)

local rollLabel = label("EMPTY / EMPTY / EMPTY / EMPTY", 145, 25)

local status = label("Recorded rolls: 0", 260, 22,
    Color3.fromRGB(160,160,170))

local function updatePrediction()
    if #history == 0 then
        prediction = nil
        predictionLabel.Text = "NO DATA"
        predictionLabel.TextColor3 =
            Color3.fromRGB(180,180,190)
        return
    end

    local counts = {}

    for _, name in ipairs(names) do
        counts[name] = 0
    end

    for _, roll in ipairs(history) do
        for _, name in ipairs(roll) do
            counts[name] += 1
        end
    end

    local best = names[1]

    for _, name in ipairs(names) do
        if counts[name] > counts[best] then
            best = name
        end
    end

    prediction = best
    predictionLabel.Text = best
    predictionLabel.TextColor3 = colors[best]
end

local function updateRoll()
    local display = {}

    for i = 1, 4 do
        display[i] = currentRoll[i] or "EMPTY"
    end

    rollLabel.Text = table.concat(display, " / ")
end

local selected = "Purple"

for i, name in ipairs(names) do
    local button = Instance.new("TextButton")
    button.Size = UDim2.fromOffset(90, 30)
    button.Position = UDim2.fromOffset(
        10 + ((i-1)%3)*100,
        180 + math.floor((i-1)/3)*35
    )
    button.BackgroundColor3 = colors[name]
    button.Text = name
    button.TextColor3 = Color3.new(1,1,1)
    button.Font = Enum.Font.GothamBold
    button.TextSize = 12
    button.Parent = main

    Instance.new("UICorner", button).CornerRadius =
        UDim.new(0, 5)

    button.MouseButton1Click:Connect(function()
        selected = name

        if #currentRoll < 4 then
            table.insert(currentRoll, selected)
            updateRoll()
        end
    end)
end

local save = Instance.new("TextButton")
save.Size = UDim2.fromOffset(140, 27)
save.Position = UDim2.fromOffset(10, 235)
save.Text = "SAVE ROLL"
save.BackgroundColor3 = Color3.fromRGB(75,115,85)
save.TextColor3 = Color3.new(1,1,1)
save.Font = Enum.Font.GothamBold
save.Parent = main

save.MouseButton1Click:Connect(function()
    if #currentRoll ~= 4 then return end

    table.insert(history, table.clone(currentRoll))
    if #history > 100 then
        table.remove(history, 1)
    end

    table.clear(currentRoll)
    updateRoll()
    updatePrediction()

    status.Text = "Recorded rolls: " .. #history
end)

local reset = Instance.new("TextButton")
reset.Size = UDim2.fromOffset(140, 27)
reset.Position = UDim2.fromOffset(160, 235)
reset.Text = "RESET"
reset.BackgroundColor3 = Color3.fromRGB(100,55,60)
reset.TextColor3 = Color3.new(1,1,1)
reset.Font = Enum.Font.GothamBold
reset.Parent = main

reset.MouseButton1Click:Connect(function()
    table.clear(history)
    table.clear(currentRoll)
    updateRoll()
    updatePrediction()
    status.Text = "Recorded rolls: 0"
end)
