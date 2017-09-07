## [Home](Home) > CallBacks
### Overview
The entry point of a Lua script is registering one or more callback functions to a **game entity** : **event** pair.  

Scripts are parsed, Callback functions collected and attached to a **game entity** to be called when core execution passes from the registered event. Event specific arguments are passed into the callback function.  

**Warning**: Only one callback function can be registered to a specific **game entity**:**event** pair across all loaded scripts.  
Subsequent registrations will overwrite the previous callback.

Registering callback functions is done by calling one of two global functions in the Lua Script.
1. [**RegisterUnitEvent**(unitid,eventid,func)](Callbacks-Parameters#registeruniteventunitideventidfunc)
2. [**RegisterGameObjectEvent**(goid,eventid,func)](Callbacks-Parameters#registergameobjecteventgoideventidfunc)

### Example
```Lua
local Script = {}
function Script.OnHealthPercent(Unit, hpPerc)
  if hpPerc < 50 then
    Unit:SendEmote(20) -- Beg emote id
  end
end
-- Drywhisker Kobold, LUA_EVENT_ON_HEALTH_PERCENT, function_reference
RegisterUnitEvent(2572, 5, Script.OnHealthPercent) 
```