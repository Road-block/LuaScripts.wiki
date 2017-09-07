## [Home](Home) > [CallBacks](Callbacks-Home) > Parameters

### RegisterUnitEvent([unitid](#unitid),[eventid](#unit-eventids),[func](#func))

#### unitid
   type: `number` (npcid example [10840](http://db.vanillagaming.org/?npc=10840) for Argent Officer Pureheart)

##### unit eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|LUA_EVENT_INITIALIZE_CREATURE|[Unit](Callback-Event-Args#unittype-entity)|
|2|LUA_EVENT_TERMINATE_CREATURE|[Unit](Callback-Event-Args#unittype-entity),[Killer](Callback-Event-Args#unittype-entity)|
|3|LUA_EVENT_INITIALIZE_COMBAT|[Unit](Callback-Event-Args#unittype-entity),[Target](Callback-Event-Args#unittype-entity)|
|4|LUA_EVENT_TERMINATE_COMBAT|[Unit](Callback-Event-Args#unittype-entity)|
|5|LUA_EVENT_ON_HEALTH_PERCENT|[Unit](Callback-Event-Args#unittype-entity),[hpPerc](Callback-Event-Args#number)|
|6|LUA_EVENT_ON_DAMAGE_DEALT|[Unit](Callback-Event-Args#unittype-entity),[Target](Callback-Event-Args#unittype-entity)|
|7|LUA_EVENT_ON_PHYSICAL_ATTACK|[Unit](Callback-Event-Args#unittype-entity),[Target](Callback-Event-Args#unittype-entity)|
|8|LUA_EVENT_ON_SPELL_CAST|[Unit](Callback-Event-Args#unittype-entity),[Spell]((Callback-Event-Args#spelltype-entity),[Target](Callback-Event-Args#unittype-entity)|
|9|LUA_EVENT_ON_DAMAGE_TAKEN|[Unit](Callback-Event-Args#unittype-entity),[Attacker](Callback-Event-Args#unittype-entity),[Amount](Callback-Event-Args#number)|
|10|LUA_EVENT_ON_PHYSICAL_DAMAGE_TAKEN|[Unit](Callback-Event-Args#unittype-entity),[Attacker](Callback-Event-Args#unittype-entity)|
|11|LUA_EVENT_ON_SPELL_TAKEN|[Unit](Callback-Event-Args#unittype-entity),[Attacker](Callback-Event-Args#unittype-entity),[Spell](Callback-Event-Args#spelltype-entity)|
|12|LUA_EVENT_ON_SPELL_DAMAGE_TAKEN|[Unit](Callback-Event-Args#unittype-entity),[Attacker](Callback-Event-Args#unittype-entity),[SpellId](Callback-Event-Args#number)|
|13|LUA_EVENT_ON_TARGET_DEATH|[Unit](Callback-Event-Args#unittype-entity),[Target](Callback-Event-Args#unittype-entity)|
|14|LUA_EVENT_ON_REACH_WAYPOINT|[Unit](Callback-Event-Args#unittype-entity),[WaypointId](Callback-Event-Args#number)|
|15|LUA_EVENT_ON_REACH_HOME|[Unit](Callback-Event-Args#unittype-entity)|
|16|LUA_EVENT_ON_INITIALIZE_QUEST|[Unit](Callback-Event-Args#unittype-entity),[QuestId](Callback-Event-Args#number),[Player](Callback-Event-Args#unittype-entity)|
|17|LLUA_EVENT_ON_CONCLUDE_QUEST|[Unit](Callback-Event-Args#unittype-entity),[QuestId](Callback-Event-Args#number),[Player](Callback-Event-Args#unittype-entity)|
|18|LUA_EVENT_ON_RECEIVE_EMOTE|[Unit](Callback-Event-Args#unittype-entity),[Player](Callback-Event-Args#unittype-entity),[EmoteId](Callback-Event-Args#number)|
|19|LUA_EVENT_ON_GOSSIP_REQUEST|[Unit](Callback-Event-Args#unittype-entity),[Player](Callback-Event-Args#unittype-entity)|
|20|LUA_EVENT_ON_AURA_ADDED|[Unit](Callback-Event-Args#unittype-entity),[AuraId](Callback-Event-Args#number)|
|21|LUA_EVENT_ON_AURA_REMOVED|[Unit](Callback-Event-Args#unittype-entity),[AuraId](Callback-Event-Args#number)|
|22|LUA_EVENT_ON_HANDLE_EVENT|[Unit](Callback-Event-Args#unittype-entity),[GossipItem](Callback-Event-Args#number),[Player](Callback-Event-Args#unittype-entity)|
|23|LUA_EVENT_AI_UPDATE|[Unit](Callback-Event-Args#unittype-entity),[mapScript](Callback-Event-Args#number),[timeDiff](Callback-Event-Args#number)|
|24|LUA_EVENT_ON_DESTRUCTION|[Unit](Callback-Event-Args#unittype-entity)|
|25|LUA_EVENT_CLEAR_SCRIPT|[Unit](Callback-Event-Args#unittype-entity)|
|26|LUA_EVENT_MAX_COUNT|[Unit](Callback-Event-Args#unittype-entity)|

#### func
   type: `function` function_reference (\***recommended**) or inline function (eg. `function(...) -- do stuff end`)  
   type: `string` "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)

### RegisterGameObjectEvent([goid](#goid),[eventid](#gameobject-eventids),[func](#func-1))

#### goid
   type: `number` (goid example [105172](http://db.vanillagaming.org/?object=105172) for Agamand Weapon Rack)

##### gameobject eventid(s)
| id|description|arguments|
|--------|--------|---------|
|1|GO_LUA_EVENT_INITIALIZE_GAMEOBJECT|[Go](Callback-Event-Args#gameobjecttype-entity)|
|2|GO_LUA_EVENT_TERMINATE_GAMEOBJECT|[Go](Callback-Event-Args#gameobjecttype-entity),[Killer](Callback-Event-Args#unittype-entity)|
|3|GO_LUA_EVENT_ACTIVATE_GAMEOBJECT|[Go](Callback-Event-Args#gameobjecttype-entity),[Player](Callback-Event-Args#unittype-entity)|
|4|GO_LUA_EVENT_AI_UPDATE|[Go](Callback-Event-Args#gameobjecttype-entity),[mapScript](Callback-Event-Args#number),[timeDiff](Callback-Event-Args#number)|
|5|GO_LUA_EVENT_DESTROY_GAMEOBJECT|[Go](Callback-Event-Args#gameobjecttype-entity)|
|6|GO_LUA_EVENT_ON_INITIALIZE_QUEST|[Go](Callback-Event-Args#gameobjecttype-entity),[QuestId](Callback-Event-Args#number),[Player](Callback-Event-Args#unittype-entity)|
|7|GO_LUA_EVENT_ON_CONCLUDE_QUEST|[Go](Callback-Event-Args#gameobjecttype-entity),[QuestId](Callback-Event-Args#number),[Player](Callback-Event-Args#unittype-entity)|
|8|GO_LUA_EVENT_MAX_COUNT|[Go](Callback-Event-Args#gameobjecttype-entity)|

#### func
   type: `function` function_reference (\***recommended**) or inline function (eg. `function(...) -- do stuff end`)  
   type: `string` "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)