**addon.toc**

```
## Interface: 80200
## Title: Your AddOn

libs/DRList-1.0/libs/LibStub/LibStub.lua # Only needed if LibStub is not already embedded
libs/DRList-1.0/DRList-1.0.xml

addon.lua
```

**addon.lua**

```lua
-- Get lib instance.
local DRList = LibStub("DRList-1.0")

-- Table for storing all DRs
local trackedPlayers = {}

local function StartDRTimer(category, unitGUID)
    trackedPlayers[unitGUID] = trackedPlayers[unitGUID] or {}
    trackedPlayers[unitGUID][category] = trackedPlayers[unitGUID][category] or {}

    local data = trackedPlayers[unitGUID][category]
    if data.expirationTime and GetTime() >= data.expirationTime then
        data.diminished = 0 -- Reset it back to undiminished
    end

    data.expirationTime = GetTime() + DRList:GetResetTime(category)
    data.diminished = DRList:GetNextDR((data.diminished or 0) + 1, category)

    -- Do your stuff here, show a frame, etc.
    --
    -- trackedPlayers[unitGUID] can now be referenced in future unit events.
    -- Make sure too check expirationTime, any expired tables should be deleted.
end

-- Register a combat log event handler
local addon = CreateFrame("Frame")
addon:RegisterEvent("COMBAT_LOG_EVENT_UNFILTERED")
addon:RegisterEvent("PLAYER_ENTERING_WORLD")
addon:SetScript("OnEvent", function(self, event)
    if event == "COMBAT_LOG_EVENT_UNFILTERED" then
        local _, eventType, _, _, _, _, _, destGUID, _, destFlags, _, spellID, _, _, auraType = CombatLogGetCurrentEventInfo()

        -- Check all debuffs found in the combat log
        if auraType == "DEBUFF" then
            -- Get the DR category or exit immediately if current debuff doesn't have a DR
            -- (This is the unlocalized DR category name, used for API functions)
            local category, sharedCategories = DRList:GetCategoryBySpellID(spellID)
            if not category then return end

            -- Check if unit that got DR debuff is a player
            -- You might also want to check if it's a pet / hostile / friendly unit depending on your needs
            local isPlayer = bit.band(destFlags, COMBATLOG_OBJECT_TYPE_PLAYER) ~= 0
            if not isPlayer then return end

            -- The debuff has faded or refreshed, DR timer starts
            if eventType == "SPELL_AURA_REMOVED" or eventType == "SPELL_AURA_REFRESH" then
                local categories = sharedCategories or { category }
                for i = 1, #categories do
                    -- local unitID = UnitTokenFromGUID(destGUID)
                    StartDRTimer(categories[#i], destGUID)
                end
            end
        end

        if eventType == "UNIT_DIED" then
            if trackedPlayers[destGUID] then
                trackedPlayers[destGUID] = nil
                -- You should also hide any frames used for destGUID
            end
        end
    elseif event == "PLAYER_ENTERING_WORLD" then
        trackedPlayers = {} -- Reset all data on loading screens
        -- You should also hide any frames used
    end
end)
```

The above is only pseudo code to quickly show how the lib is intended to be used. For full real world usage examples see Gladdy Classic, GladiusEx, Diminish or TellMeWhen. 