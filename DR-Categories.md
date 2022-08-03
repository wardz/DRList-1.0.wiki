These are all the unlocalized DR categories used for API functions in DRList-1.0. (Case sensitive)   
You may retrieve localized categories using `DRList:GetCategoryLocalization('categoryName')` or `DRList.categoryNames[gameExpansion]['categoryName']`.  
  
For a list of localized categories instead, see [here.](https://www.curseforge.com/wow/addons/drlist-1-0/localization)  
See `DRList-1.0/Spells.lua` for the actual DR spell data.

## Categories for Retail WoW

* disorient
* incapacitate
* silence
* stun
* root
* disarm
* taunt
* knockback

## Categories for Classic WoW

* incapacitate
* stun
* root
* random_stun
* random_root
* fear
* mind_control
* frost_shock
* kidney_shot

## Categories for TBC WoW

* disorient
* incapacitate
* stun
* root
* random_stun
* random_root
* disarm
* fear
* scatter
* mind_control
* kidney_shot
* death_coil
* unstable_affliction
* chastise
* counterattack

## Categories for Wotlk WoW

* incapacitate
* stun
* root
* random_stun
* random_root
* disarm
* fear
* scatter
* silence
* mind_control
* opener_stun
* horror
* counterattack
* cyclone
* charge
* taunt

## PvE Categories for Retail WoW

Note that this is only for mobs, player pets have DR on all categories as usual.  
As of BfA, all categories are now on DR against quest and elite/rare mobs. (See `UnitClassification()` and `UnitIsQuestBoss()`)
Meanwhile normal mobs have DR only to the following categories below:

* taunt
* stun
* root

## PvE Categories for Classic WoW

* stun
* kidney_shot

## PvE Categories for TBC WoW

* stun
* kidney_shot
* random_stun

## PvE Categories for Wotlk WoW

* stun
* opener_stuun
* random_stun
* taunt

## Knockback Notes (Retail)

* Knockback category is experimental.
* DR duration for knockbacks are 10s instead of 18s and is immediately immune after first DR.
* These may only be tracked on first `SPELL_AURA_APPLIED`, except for _Ursol's Vortex_ which may only be tracked on `SPELL_AURA_REFRESH` or second `SPELL_AURA_APPLIED` triggered within 10s.

## Taunt Notes (Retail / Wotlk)

* Taunts are immune after the fifth instead of third application.
* Not all mobs have taunt DR.