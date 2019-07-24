These are all the unlocalized DR categories used for API functions in DRList-1.0. (Case sensitive)   
You may retrieve localized categories using ```DRList:GetCategoryLocalization('categoryName')``` or ```DRList.categoryNames[gameExpansion]['categoryName']```.  

For a list of localized categories instead, see [here.](https://wow.curseforge.com/projects/drlist-1-0/localization)

## Categories for Retail WoW
* disorient
* incapacitate
* silence
* stun
* root
* disarm
* taunt
* knockback

## (WIP) Categories for Classic WoW
* incapacitate
* stun
* silence (unverified)
* root
* disarm (unverified)
* charge
* opener_stun (Cheap Shot/Pounce, unverified)
* random_stun (from procs)
* random_root
* fear
* death_coil (unverified)
* mind_control
* scatter_shot
* frost_shock
* entrapment (unverified)

## PvE Categories for Retail WoW
Note that this is only for mobs, player pets have DR on all categories.  
Also taunt, root & cyclone only have DR against special mobs. (See ```UnitClassification()``` and ```UnitIsQuestBoss()```)  
* taunt
* stun
* root
* cyclone

## PvE Categories for Classic WoW
* stun

## Knockback Notes (Retail)
* Knockback category is experimental.
* Only multi target knockbacks have a DR.
* DR duration for knockbacks are 10s instead of 18s and is immediately immune after first DR.
* These may only be tracked on first ```SPELL_AURA_APPLIED```, except for _Ursol's Vortex_ which may only be tracked on ```SPELL_AURA_REFRESH``` or second ```SPELL_AURA_APPLIED``` triggered within 10s.