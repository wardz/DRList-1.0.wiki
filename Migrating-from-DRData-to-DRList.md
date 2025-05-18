### Migrating from DRData to DRList

- Any references to `DRData` must be changed to `DRList`. *Updating the LibStub call is usually enough.*
- Replace any usage of obsolete `DRData:GetProviders()` with [DRList:GetSpells()](https://wardz.github.io/DRList-1.0/#Lib:GetSpells).
- Replace any usage of obsolete `DRData:IterateProviders()` with [DRList:IterateSpellsByCategory()](https://wardz.github.io/DRList-1.0/#Lib:IterateSpellsByCategory).
- When referencing internal tables **directly**, you must now include the current [expansion](https://github.com/wardz/DRList-1.0/blob/2cd8c6758e512e60430729c88b649443580abe58/DRList-1.0/DRList-1.0.lua#L128) as an additional table subkey.
  E.g `DRData.categoryNames` to `DRList.categoryNames.retail`. The only exception for this is the spell list table.  
  *Consider using the corresponding API functions instead.*
- **Note:** `DRList:GetSpellCategory(x)` now has an optional [second return value](https://wardz.github.io/DRList-1.0/#Lib:GetCategoryBySpellID) for spells with shared DRs.
  - `DRList.spellList[spellID]` returns a `table` instead of a `string` for spellIds with shared DRs.