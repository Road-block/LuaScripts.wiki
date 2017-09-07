## [Home](Home) > [CallBacks](Callbacks-Home) > Event Arguments

- ### unittype entity
  `userdata / table` has [[unit methods|Units-Home]].
  - Unit
  - Killer
  - Target
  - Attacker
  - Player

- ### gameobjecttype entity
  `userdata / table` has [[gameobject methods|GameObjects-Home]].
  - Go

- ### spelltype entity
  `userdata / table` has [[spell methods|Spells-Home]].
  - Spell

- ### number
  Primitive that carries specific information in context. See below for details.
  - hpPerc (health percentage 1-100)
  - Amount (damage amount)
  - SpellId (eg. [15286](http://db.vanillagaming.org/?spell=15286))
  - WaypointId (id in a series of waypoint ids comprising a path)
  - QuestId (eg. [3103](http://db.vanillagaming.org/?quest=3103))
  - EmoteId (eg. [100](https://github.com/satan666/WOW-UI-SOURCE/blob/master/FrameXML/ChatFrame.lua#L578))
  - AuraId  (eg. [1243](http://db.vanillagaming.org/?spell=1243))
  - GossipItem
  - mapScript
  - timeDiff (time since last call into AIUpdate)