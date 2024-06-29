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
            -- If you want to track target, focus etc you need to also keep track of every guid so that data
            -- is not overwritten or reset on target lost/switched. For static units such as arena123, you
            -- can usually just reset their guids on PLAYER_ENTERING_WORLD, or GROUP_ROSTER_UPDATE for party members.
            -- (But be warned that arena123 is also used in battlegrounds + brawls)
            --
            -- You probably also want to track how many times the DR has been triggered for a guid so you can get
            -- the current DR status (immune, half, etc), @see DRLib:GetNextDR().

            StartYourTimer(category, destGUID)
            if sharedCategories do -- See issue #19 or 1.5.0 changelogs
                for i = 2, #sharedCategories do
                    StartYourTimer(sharedCategories[#i], destGUID)
                end
            end
        end
    end
end)
```