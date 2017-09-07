## [Home](Home) > [CallBacks](Callbacks-Home) > Parameters

### RegisterUnitEvent([unitid](#unitid),[eventid](#unit-eventids),[func](#func))

#### unitid
   type: `number` (npcid example [10840](http://db.vanillagaming.org/?npc=10840) for Argent Officer Pureheart)

##### unit eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|LUA_EVENT_INITIALIZE_CREATURE|[Unit](Callback-Event-Args)|
|2|LUA_EVENT_TERMINATE_CREATURE|[Unit](Callback-Event-Args),[Killer](Callback-Event-Args)|
|3|LUA_EVENT_INITIALIZE_COMBAT|[Unit](Callback-Event-Args),[Target](Callback-Event-Args)|
|4|LUA_EVENT_TERMINATE_COMBAT|[Unit](Callback-Event-Args)|
|5|LUA_EVENT_ON_HEALTH_PERCENT|[Unit](Callback-Event-Args),[hpPerc](Callback-Event-Args)|
|6|LUA_EVENT_ON_DAMAGE_DEALT|[Unit](Callback-Event-Args),[Target](Callback-Event-Args)|
|7|LUA_EVENT_ON_PHYSICAL_ATTACK|[Unit](Callback-Event-Args),[Target](Callback-Event-Args)|
|8|LUA_EVENT_ON_SPELL_CAST|[Unit](Callback-Event-Args),[Spell](Callback-Event-Args),[Target](Callback-Event-Args)|
|9|LUA_EVENT_ON_DAMAGE_TAKEN|[Unit](Callback-Event-Args),[Attacker](Callback-Event-Args),Amount|
|10|LUA_EVENT_ON_PHYSICAL_DAMAGE_TAKEN|[Unit](Callback-Event-Args),[Attacker](Callback-Event-Args)|
|11|LUA_EVENT_ON_SPELL_TAKEN|[Unit](Callback-Event-Args),[Attacker](Callback-Event-Args),Spell|
|12|LUA_EVENT_ON_SPELL_DAMAGE_TAKEN|[Unit](Callback-Event-Args),[Attacker](Callback-Event-Args),SpellId|
|13|LUA_EVENT_ON_TARGET_DEATH|[Unit](Callback-Event-Args),[Target](Callback-Event-Args)|
|14|LUA_EVENT_ON_REACH_WAYPOINT|[Unit](Callback-Event-Args),[WaypointId](Callback-Event-Args)|
|15|LUA_EVENT_ON_REACH_HOME|[Unit](Callback-Event-Args)|
|16|LUA_EVENT_ON_INITIALIZE_QUEST|[Unit](Callback-Event-Args),[QuestId](Callback-Event-Args),[Player](Callback-Event-Args)|
|17|LLUA_EVENT_ON_CONCLUDE_QUEST|[Unit](Callback-Event-Args),[QuestId](Callback-Event-Args),[Player](Callback-Event-Args)|
|18|LUA_EVENT_ON_RECEIVE_EMOTE|[Unit](Callback-Event-Args),[Player](Callback-Event-Args),EmoteId|
|19|LUA_EVENT_ON_GOSSIP_REQUEST|[Unit](Callback-Event-Args),[Player](Callback-Event-Args)|
|20|LUA_EVENT_ON_AURA_ADDED|[Unit](Callback-Event-Args),[AuraId](Callback-Event-Args)|
|21|LUA_EVENT_ON_AURA_REMOVED|[Unit](Callback-Event-Args),[AuraId](Callback-Event-Args)|
|22|LUA_EVENT_ON_HANDLE_EVENT|[Unit](Callback-Event-Args),GossipItem,[Player](Callback-Event-Args)|
|23|LUA_EVENT_AI_UPDATE|[Unit](Callback-Event-Args),[mapScript](Callback-Event-Args),[timeDiff](Callback-Event-Args)|
|24|LUA_EVENT_ON_DESTRUCTION|[Unit](Callback-Event-Args)|
|25|LUA_EVENT_CLEAR_SCRIPT|[Unit](Callback-Event-Args)|
|26|LUA_EVENT_MAX_COUNT|[Unit](Callback-Event-Args)|

#### func
   type: `function` function_reference (\***recommended**) or inline function (eg. `function(...) -- do stuff end`)  
   type: `string` "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)

### RegisterGameObjectEvent([goid](#goid),[eventid](#gameobject-eventids),[func](#func-1))

#### goid
   type: `number` (goid example [105172](http://db.vanillagaming.org/?object=105172) for Agamand Weapon Rack)

##### gameobject eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|GO_LUA_EVENT_INITIALIZE_GAMEOBJECT|[Go](Callback-Event-Args)|
|2|GO_LUA_EVENT_TERMINATE_GAMEOBJECT|[Go](Callback-Event-Args),[Killer](Callback-Event-Args)|
|3|GO_LUA_EVENT_ACTIVATE_GAMEOBJECT|[Go](Callback-Event-Args),[Player](Callback-Event-Args)|
|4|GO_LUA_EVENT_AI_UPDATE|[Go](Callback-Event-Args),[mapScript](Callback-Event-Args),[timeDiff](Callback-Event-Args)|
|5|GO_LUA_EVENT_DESTROY_GAMEOBJECT|[Go](Callback-Event-Args)|
|6|GO_LUA_EVENT_ON_INITIALIZE_QUEST|[Go](Callback-Event-Args),[QuestId](Callback-Event-Args),[Player](Callback-Event-Args)|
|7|GO_LUA_EVENT_ON_CONCLUDE_QUEST|[Go](Callback-Event-Args),[QuestId](Callback-Event-Args),[Player](Callback-Event-Args)|
|8|GO_LUA_EVENT_MAX_COUNT|[Go](Callback-Event-Args)|

#### func
   type: `function` function_reference (\***recommended**) or inline function (eg. `function(...) -- do stuff end`)  
   type: `string` "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)