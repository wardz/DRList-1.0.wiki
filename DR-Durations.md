**How long it takes for a DR to expire, ```DRList:GetResetTime(category)```:**
- For Retail, 18s after debuff has broken.
- For Classic, 15-20s after debuff has broken. (first server batch tick after 15s have passed)
- For Knockback category, 10 seconds after spell hit.
  
**Successive diminished durations, ```DRList:GetNextDR(diminished, category)```:**
- Taunt decreases by 35% and is immune at 5th application. _(1.0, 0.65, 0.42, 0.27, 0)_
- Knockback is immediately immune after first application. _(1.0, 0)_
- All other categories decreases by 50% and are immune at 4th application. _(1.0, 0.50, 0.25, 0)_