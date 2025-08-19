local Players = game:GetService("Players")
local player = Players.LocalPlayer or Players.PlayerAdded:Wait()

-- Track Loaded Scripts
local scriptExecuted = false
local loadedScripts = {}
local function loadScript(url)
    if loadedScripts[url] then return end
    loadedScripts[url] = true
    local success, result = pcall(function()
        return loadstring(game:HttpGet(url, true))()
    end)
    if not success then
        warn("[Failed to load]:", url, result)
    end
end

-- Check for special place IDs first
local pid = game.PlaceId
local specialPlaceIds = {
    [109983668079237] = true,
    [128762245270197] = true,
    [96342491571673] = true
}

if specialPlaceIds[pid] then
    local success1, result1 = pcall(function()
        loadScript("https://gist.githubusercontent.com/UCT-hub/769838a7645329b19dafed8a5eea25ee/raw/bddf269ea9ff1a37c5d82d72c0a870fcad830fd4/gistfile1.txt")
    end)
    local success2, result2 = pcall(function()
        loadScript("https://gist.githubusercontent.com/UCT-hub/fd412f6b3f9168f1798c63f1eab1aa4d/raw/8f47c09e53dfa3e9e948a9e5c927c33bd941a753/gistfile1.txt")
    end)
    
    if not success1 then
        warn("Failed to load Stel script:", result1)
    end
    if not success2 then
        warn("Failed to load Warger script:", result2)
    end
    return
end
