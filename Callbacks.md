## [Home](Home) > CallBacks
### Overview
The entry point of a Lua script is registering one or more callback functions to a **game entity** : **event** pair.  
That is where execution starts.

Scripts are parsed, Callback functions collected and attached to a **game entity** to be called when execution passes from the specified event.  
Only one callback function can be registered to a specific **game entity**:**event** pair.  
**Warning**: Subsequent registrations will overwrite the previous callback.

Registering callback functions is done by calling one of two global functions in the Lua Script.
- **RegisterUnitEvent**([unitid](#unitid),[eventid](#eventid),[func](#func))
- **RegisterGameObjectEvent**([goid](#goid),[eventid](#eventid),[func](#func))

#### unitid
   `int` : npcid (example [10840](http://db.vanillagaming.org/?npc=10840) for Argent Officer Pureheart)
#### goid
   `int` : goid (example [105172](http://db.vanillagaming.org/?object=105172) for Agamand Weapon Rack)
#### eventid
| id|description|arguments|
|--------|--------|---------|
|1|LUA_EVENT_INITIALIZE_CREATURE||
|2|LUA_EVENT_TERMINATE_CREATURE||
|3|LUA_EVENT_INITIALIZE_COMBAT||
|4|LUA_EVENT_TERMINATE_COMBAT||
|5|LUA_EVENT_ON_HEALTH_PERCENT||
|6|LUA_EVENT_ON_DAMAGE_DEALT||
|7|LUA_EVENT_INITIALIZE_CREATURE||
|8|LUA_EVENT_INITIALIZE_CREATURE||
|9|LUA_EVENT_INITIALIZE_CREATURE||
|10|LUA_EVENT_INITIALIZE_CREATURE||
|11|LUA_EVENT_INITIALIZE_CREATURE||
|12|LUA_EVENT_INITIALIZE_CREATURE||
|13|LUA_EVENT_INITIALIZE_CREATURE||
|14|LUA_EVENT_INITIALIZE_CREATURE||
|15|LUA_EVENT_INITIALIZE_CREATURE||
|16|LUA_EVENT_INITIALIZE_CREATURE||
|17|LUA_EVENT_INITIALIZE_CREATURE||
|18|LUA_EVENT_INITIALIZE_CREATURE||
|19|LUA_EVENT_INITIALIZE_CREATURE||
|20|LUA_EVENT_INITIALIZE_CREATURE||
|21|LUA_EVENT_INITIALIZE_CREATURE||
|22|LUA_EVENT_INITIALIZE_CREATURE||
|23|LUA_EVENT_INITIALIZE_CREATURE||
|24|LUA_EVENT_INITIALIZE_CREATURE||
|25|LUA_EVENT_INITIALIZE_CREATURE||
#### func
   `function` : function_reference (\***recommended**)  
   `string`: "functionname" (only works when the function declaration is in the global namespace \*_not recommended_)

### Example
```Lua

```