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

-- Register a combat log event handler
local addon = CreateFrame("Frame")
addon:RegisterEvent("COMBAT_LOG_EVENT_UNFILTERED")
addon:SetScript("OnEvent", function(self, event)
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

            -- Store some data relative to destGUID, do your stuff, etc, then make sure to wipe it after 18s (@see DRList:GetResetTime())
            local categories = sharedCategories or { category }
            for i = 1, #categories do
                -- Recommended table structure for storing data: trackedUnits[destGUID][category] = {}
                --
                -- local data = trackedUnits[destGUID][category]
                -- data.expiration = GetTime() + DRList:GetResetTime(category)
                -- data.diminished = DRList:GetNextDR((data.diminished or 0) + 1, category)
                --
                -- You can then check if trackedUnits[destGUID] exists and iterate through it in other unit events.
                -- Make sure to then check "GetTime() >= data.expiration" to see if the DR data has expired.

                -- local unitID = UnitTokenFromGUID(destGUID)
                StartYourDRTimer(categories[#i], destGUID)
            end
        end
    end

    if eventType == "UNIT_DIED" then
        -- Delete any stored DR data for destGUID. (E.g trackedUnits[destGUID] = nil)
        -- You probably also want to delete all DRs on loading screens. (PLAYER_ENTERING_WORLD)
    end
end)
```

The above is only pseudo code to quickly show how the lib is intended to be used. For full real world usage examples see Gladdy Classic, GladiusEx, Diminish or TellMeWhen. 