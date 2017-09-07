## [Home](Home) > CallBacks
### Overview
The entry point of a Lua script is registering one or more callback functions to a **game entity** : **event** pair.  

Scripts are parsed, Callback functions collected and attached to a **game entity** to be called when core execution passes from the registered event. Event specific arguments are passed into the callback function.  

**Warning**: Only one callback function can be registered to a specific **game entity**:**event** pair across all loaded scripts.  
Subsequent registrations will overwrite the previous callback.

Registering callback functions is done by calling one of two global functions in the Lua Script.
1. **RegisterUnitEvent**([unitid](#unitid),[eventid](#unit-eventids),[func](#func))
2. **RegisterGameObjectEvent**([goid](#goid),[eventid](#gameobject-eventids),[func](#func))

#### unitid
   type: `number` (npcid example [10840](http://db.vanillagaming.org/?npc=10840) for Argent Officer Pureheart)
##### unit eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|LUA_EVENT_INITIALIZE_CREATURE||
|2|LUA_EVENT_TERMINATE_CREATURE||
|3|LUA_EVENT_INITIALIZE_COMBAT||
|4|LUA_EVENT_TERMINATE_COMBAT||
|5|LUA_EVENT_ON_HEALTH_PERCENT||
|6|LUA_EVENT_ON_DAMAGE_DEALT||
|7|LUA_EVENT_ON_PHYSICAL_ATTACK||
|8|LUA_EVENT_ON_SPELL_CAST||
|9|LUA_EVENT_ON_DAMAGE_TAKEN||
|10|LUA_EVENT_ON_PHYSICAL_DAMAGE_TAKEN||
|11|LUA_EVENT_ON_SPELL_TAKEN||
|12|LUA_EVENT_ON_SPELL_DAMAGE_TAKEN||
|13|LUA_EVENT_ON_TARGET_DEATH||
|14|LUA_EVENT_ON_REACH_WAYPOINT||
|15|LUA_EVENT_ON_REACH_HOME||
|16|LUA_EVENT_ON_INITIALIZE_QUEST||
|17|LLUA_EVENT_ON_CONCLUDE_QUEST||
|18|LUA_EVENT_ON_RECEIVE_EMOTE||
|19|LUA_EVENT_ON_GOSSIP_REQUEST||
|20|LUA_EVENT_ON_AURA_ADDED||
|21|LUA_EVENT_ON_AURA_REMOVED||
|22|LUA_EVENT_ON_HANDLE_EVENT||
|23|LUA_EVENT_AI_UPDATE||
|24|LUA_EVENT_ON_DESTRUCTION||
|25|LUA_EVENT_CLEAR_SCRIPT||
|26|LUA_EVENT_MAX_COUNT||
#### goid
   type: `number` (goid example [105172](http://db.vanillagaming.org/?object=105172) for Agamand Weapon Rack)
##### gameobject eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|GO_LUA_EVENT_INITIALIZE_GAMEOBJECT||
|2|GO_LUA_EVENT_TERMINATE_GAMEOBJECT||
|3|GO_LUA_EVENT_ACTIVATE_GAMEOBJECT||
|4|GO_LUA_EVENT_AI_UPDATE||
|5|GO_LUA_EVENT_DESTROY_GAMEOBJECT||
|6|GO_LUA_EVENT_ON_INITIALIZE_QUEST||
|7|GO_LUA_EVENT_ON_CONCLUDE_QUEST||
|8|GO_LUA_EVENT_MAX_COUNT||
#### func
   type: `function` function_reference (\***recommended**)  
   type: `string` "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)

### Example
```Lua
local Script = {}
function Script.OnHealthPercent(Unit, hpPerc)
  if hpPerc < 50 then
    Unit:SendEmote(8) -- Beg emote id
  end
end
-- Drywhisker Kobold, LUA_EVENT_ON_HEALTH_PERCENT, function_reference
RegisterUnitEvent(2572, 5, Script.OnHealthPercent) 
```