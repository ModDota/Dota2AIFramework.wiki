Table of Contents:
* [Global functions](#global-functions)
* [Unit functions](#unit-functions)
* [Ability functions](#ability-functions)

#Global functions
**AI_FindUnitsInRadius( Position, CacheUnit, Radius, TeamFilter, TypeFilter, FlagFilter, Order, CanGrowCache )**<br>
Finds units in a radius with some parameters.<br><br>
**Modification:** Can only find units visible by the AI's team.<br>
**Parameters:**
* Position - The center of the circle to search in
* CacheUnit - The cache unit.
* Radius - The radius to search in
* TeamFilter - DOTA_UNIT_TARGET_TEAM_* filter.
* TypeFilter - DOTA_UNIT_TARGET_TYPE_* filter.
* FlagFilter - DOTA_UNIT_TARGET_FLAG_* filter.
* Order - The order to return results in.
* CanGrowCache - Can the search grow the cache.

***

**AI_EntIndexToHScript( ent_index )**<br>
Return the entity by its entity index.<br><br>
**Modification:** Returns wrapped units/abilities.<br>
**Parameters:**
* ent_index - The entity index of a unit or ability.

***

**AI_MinimapEvent( entity, xCoord, yCoord, eventType, eventDuration )**<br>
Fire an event on the minimap.<br><br>
**Modification:** Removed team parameter, limited to entities in vision.<br>
**Parameters:**
* entity - Entity the event was fired on ( can be nil ).
* xCoord - The x-coordinate of the event.
* yCoord - The y-coordinate of the event.
* eventType - The type of the event, DOTA_MINIMAP_EVENT_*.
* eventDuration - The duration of the minimap event.

***

**AI_ExecuteOrderFromTable( ent_index )**<br>
Execute an order from a table<br><br>
**Modification:** Only works for units of the AI, and the target entity is not in fog.<br>
**Parameters:**
* table - The order table, contains the following parameters:
	+ UnitIndex - The entity index of the unit the order is given to.
	+ OrderType - The type of unit given.
	+ TargetIndex - (OPTIONAL) The entity index of the target unit.
	+ AbilityIndex - (OPTIONAL) The entity index of the target unit.
	+ Position - (OPTIONAL) The (vector) position of the order.
	+ Queue - (OPTIONAL) Queue the order or not (boolean).

***

**AI_Say( player, message, teamOnly )**<br>
Make a player say something in chat.<br><br>
**Modification:** Only works for players owned by the AI, uses player ID instead of player.<br>
**Parameters:**
* playerID - The id of the player doing the talking.
* message - The message.
* teamOnly - Is the message in team chat or not (boolean).

***

#Unit functions
**unit:GetAbsOrigin()**<br>
Get the position of the unit.<br><br>
**Modification:** Return nil when unit is in fog of war.<br>
**Parameters:** -

***

**unit:GetOrigin()**<br>
Get the position of the unit.<br><br>
**Modification:** Return nil when unit is in fog of war.<br>
**Parameters:** -

***

**unit:GetPlayerOwnerID()**<br>
Get the ID of the player owning this unit.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**unit:GetHealth()**<br>
Get the health of the unit.<br><br>
**Modification:** Return nil when unit is in fog of war.<br>
**Parameters:** -

***

**unit:GetMaxHealth()**<br>
Get the maximum health of the unit.<br><br>
**Modification:** Return nil when unit is in fog of war.<br>
**Parameters:** -

***

**unit:GetModelName()**<br>
Get the model name of the unit.<br><br>
**Modification:** Return nil when unit is in fog of war.<br>
**Parameters:** -

***

**unit:GetOwner()**<br>
Get the owner of the unit.<br><br>
**Modification:** Wrap result.<br>
**Parameters:** -

***

**unit:GetOwnerEntity()**<br>
Get the owner of the unit.<br><br>
**Modification:** Wrap result.<br>
**Parameters:** -

***

**unit:GetTeam()**<br>
Get the team of the unit.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**unit:GetTeamNumber()**<br>
Get the team of the unit.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**unit:IsAlive()**<br>
Return if the unit is alive or not.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**unit:GetAbilityByIndex( index )**<br>
Retrieve an ability by index from the unit.<br><br>
**Modification:** Wrap the result, only works if unit is in vision, nil otherwise.<br>
**Parameters:**
* index - The index of the ability on the unit

***

**unit:FindAbilityByName( name )**<br>
Retrieve an ability by index from the unit.<br><br>
**Modification:** -<br>
**Parameters:**
* name - The name of the ability to look up.

***

**entity:GetClassname()**<br>
Get the classname of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**entity:GetEntityHandle()**<br>
Get the entity handle of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**entity:GetEntityIndex()**<br>
Get the entity index of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**entity:GetName()**<br>
Get the name of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***

#Ability functions
**ability:GetCooldown( level )**<br>
Get the cooldown for a certain level of the ability.<br><br>
**Modification:** -<br>
**Parameters:**
* Level - The level to query the cooldown for.

***

**ability:GetCooldownTime()**<br>
Get the cooldown time for the current level of the ability.<br><br>
**Modification:** Only returns times for abilities of teammates, 0 otherwise.<br>
**Parameters:** -

***

**ability:GetCooldownTimeRemaining()**<br>
Get the remaining cooldown time for the ability.<br><br>
**Modification:** Only returns times for abilities of teammates, 0 otherwise.<br>
**Parameters:** -

***

**ability:GetAbilityType()**<br>
Get the type of the ability.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetAbilityDamage()**<br>
Get the damage an ability does.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetAbilityDamageType()**<br>
Get the type of damage an ability does.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetAbilityTargetFlags()**<br>
Get the target flags of an ability.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetAbilityTargetTeam()**<br>
Get the target team of an ability.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetAbilityTargetType()**<br>
Get the target type of an ability.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetAutoCastState()**<br>
Get the auto-cast state (enabled/disabled) of the ability.<br><br>
**Modification:** Only works for allied units, false otherwise.<br>
**Parameters:** -

***

**ability:GetBackswingTime()**<br>
Get the backswing time of an ability.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetCastPoint()**<br>
Get the cast point of an ability.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**ability:GetAbilityIndex()**<br>
Get the index of the ability on the unit.<br><br>
**Modification:** Only works in vision<br>
**Parameters:** -

***

**ability:GetChannelledManaCostPerSecond( level )**<br>
Get manacost per second during channel for some level of the ability.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**entity:GetClassname()**<br>
Get the classname of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**entity:GetEntityHandle()**<br>
Get the entity handle of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**entity:GetEntityIndex()**<br>
Get the entity index of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***

**entity:GetName()**<br>
Get the name of the entity.<br><br>
**Modification:** -<br>
**Parameters:** -

***
