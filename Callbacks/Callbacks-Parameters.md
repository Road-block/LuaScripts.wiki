## [Home](Home) > [CallBacks](Callbacks-Home) > Parameters

### RegisterUnitEvent([unitid](#unitid),[eventid](#unit-eventids),[func](#func))

#### unitid
   type: `number` (npcid example [10840](http://db.vanillagaming.org/?npc=10840) for Argent Officer Pureheart)

##### unit eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|LUA_EVENT_INITIALIZE_CREATURE|[Unit]()|
|2|LUA_EVENT_TERMINATE_CREATURE|[Unit]()|
|3|LUA_EVENT_INITIALIZE_COMBAT|[Unit]()|
|4|LUA_EVENT_TERMINATE_COMBAT|[Unit]()|
|5|LUA_EVENT_ON_HEALTH_PERCENT|[Unit]()|
|6|LUA_EVENT_ON_DAMAGE_DEALT|[Unit]()|
|7|LUA_EVENT_ON_PHYSICAL_ATTACK|[Unit]()|
|8|LUA_EVENT_ON_SPELL_CAST|[Unit]()|
|9|LUA_EVENT_ON_DAMAGE_TAKEN|[Unit]()|
|10|LUA_EVENT_ON_PHYSICAL_DAMAGE_TAKEN|[Unit]()|
|11|LUA_EVENT_ON_SPELL_TAKEN|[Unit]()|
|12|LUA_EVENT_ON_SPELL_DAMAGE_TAKEN|[Unit]()|
|13|LUA_EVENT_ON_TARGET_DEATH|[Unit]()|
|14|LUA_EVENT_ON_REACH_WAYPOINT|[Unit]()|
|15|LUA_EVENT_ON_REACH_HOME|[Unit]()|
|16|LUA_EVENT_ON_INITIALIZE_QUEST|[Unit]()|
|17|LLUA_EVENT_ON_CONCLUDE_QUEST|[Unit]()|
|18|LUA_EVENT_ON_RECEIVE_EMOTE|[Unit]()|
|19|LUA_EVENT_ON_GOSSIP_REQUEST|[Unit]()|
|20|LUA_EVENT_ON_AURA_ADDED|[Unit]()|
|21|LUA_EVENT_ON_AURA_REMOVED|[Unit]()|
|22|LUA_EVENT_ON_HANDLE_EVENT|[Unit]()|
|23|LUA_EVENT_AI_UPDATE|[Unit]()|
|24|LUA_EVENT_ON_DESTRUCTION|[Unit]()|
|25|LUA_EVENT_CLEAR_SCRIPT|[Unit]()|
|26|LUA_EVENT_MAX_COUNT|[Unit]()|

#### func
   type: `function` function_reference (\***recommended**) or inline function (eg. `function(...) -- do stuff end`)  
   type: `string` "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)

### RegisterGameObjectEvent([goid](#goid),[eventid](#gameobject-eventids),[func](#func))

#### goid
   type: `number` (goid example [105172](http://db.vanillagaming.org/?object=105172) for Agamand Weapon Rack)

##### gameobject eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|GO_LUA_EVENT_INITIALIZE_GAMEOBJECT|[Go]()|
|2|GO_LUA_EVENT_TERMINATE_GAMEOBJECT|[Go]()|
|3|GO_LUA_EVENT_ACTIVATE_GAMEOBJECT|[Go]()|
|4|GO_LUA_EVENT_AI_UPDATE|[Go]()|
|5|GO_LUA_EVENT_DESTROY_GAMEOBJECT|[Go]()|
|6|GO_LUA_EVENT_ON_INITIALIZE_QUEST|[Go]()|
|7|GO_LUA_EVENT_ON_CONCLUDE_QUEST|[Go]()|
|8|GO_LUA_EVENT_MAX_COUNT|[Go]()|

#### func
   type: `function` function_reference (\***recommended**) or inline function (eg. `function(...) -- do stuff end`)  
   type: `string` "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)