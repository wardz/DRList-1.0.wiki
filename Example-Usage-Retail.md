See [here](https://wardz.github.io/DRList-1.0/) for API documentation.
----

**addon/addon.toc**

```
## Interface: 80200
## Title: addon
libs/DRList-1.0/libs/LibStub/LibStub.lua # Only needed if LibStub is not already included
libs/DRList-1.0/DRList-1.0.xml

addon.lua
```

**addon/addon.lua**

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
        -- Get the DR category or exit immediately if spell/debuff doesn't have a DR
        -- This is the unlocalized category name, used for API functions.
        local category = DRList:GetCategoryBySpellID(spellID)
        if not category or category == "knockback" then return end
        -- knockback category is experimental, you can keep it if you want but it is not that accurate.

        -- Check if unit that got Crowd Control aura is a player
        -- You might also want to check if it's hostile or not depending on your needs
        -- https://wow.gamepedia.com/UnitFlag
        local isPlayer = bit.band(destFlags, COMBATLOG_OBJECT_TYPE_PLAYER) ~= 0
        if not isPlayer then return end

        -- CC aura has faded or refreshed, DR starts
        if eventType == "SPELL_AURA_REMOVED" or eventType == "SPELL_AURA_REFRESH" then
            -- Store some data relative to destGUID, do your stuff, etc, then make sure to wipe it after 18s (DRList:GetResetTime())
            -- If you want to track target, focus etc you need to also keep track of every guid so that data
            -- is not overwritten or reset on target lost/switched. For static units such as arena123, you
            -- can just reset their guids on PLAYER_ENTERING_WORLD, or GROUP_ROSTER_UPDATE for party members.
            --
            -- You probably also want to track how many times the DR has been triggered for a guid so you can get
            -- the current DR status (immune, half, etc), @see DRLib:GetNextDR()
        end
    end
end)
```

For slightly better performance you can also index the spell list table directly.
```lua
local DRList = LibStub("DRList-1.0") -- store these somewhere outside the function
local spellList = DRList:GetSpells()

-- DRList:GetCategoryBySpellID(spellID) can now be replaced with:
local category = spellList[spellID]
```
