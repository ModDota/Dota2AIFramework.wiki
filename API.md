#API Documentation
Table of Contents:
* [Globals](#globals)
* [CBaseEntity](#cbaseentity)

##Globals
These are the functions available in the global scope.

###Globals.AI_FindUnitsInRadius()
```Lua
unitsTable = AI_FindUnitsInRadius(position, cacheUnit, radius, teamFilter, typeFilter, flagFilter, order, canGrowCache)
```
Arguments:
* *Vector* position
* *handle* cacheUnit
* *Vector* radius
* *int* [teamFilter](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/API#DOTA_UNIT_TARGET_TEAM)
* *int* [typeFilter](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/API#DOTA_UNIT_TARGET_TYPE)
* *int* [flagFilter](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/API#DOTA_UNIT_TARGET_FLAGS)
* *int* [order](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/API#Find_Types)
* *bool* canGrowCache

Changes from valve lib:
* Removed team argument
* returns our version of units

##CBaseEntity
These are the functions available on every entity
###CBaseEntity.GetAbsOrigin()
```Lua
originVector = unit:GetAbsOrigin()
```
Arguments:
* N/A

Changes from valve lib:
* Only returns output when in vision, else `nil`

##CDOTA_BaseNPC
These are the functions available on a DOTA Unit
###CDOTA_BaseNPC.GetAbilityByIndex()
```Lua
abilityHandle = unit:GetAbilityByIndex(index)
```
Arguments:
* *int* index

Changes from valve lib:
* Returns our version of abilities

##CDOTABaseAbility
These are the fucntions available on every ability
###CDOTABaseAbility.GetCooldownTime()
```Lua
cooldown = ability:GetCooldownTime()
```
Arguments:
* N/A

Changes from valve lib:
* Only returns correct result when ability is owned by allied unit, else `0`

###CDOTABaseAbility.GetCooldown()
```Lua
cooldown = ability:GetCooldownTime(1)
```

Arguments:
* *int* level

Changes from valve lib:
* N/A