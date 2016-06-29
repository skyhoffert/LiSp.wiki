The loop of the program will probably differ from this, especially if it incorporates multi-threading, but this is roughly what needs to happen each loop of the game.


## Program Flow
Program begins, settings loaded from save file, frame is created, panel for drawing is created ->


(Before actions)  
core.processinput calls-> level.processinput calls-> entities.processinput

(At a certain rate)  
core.actions calls-> level.actions calls-> entities.actions

(At a possibly different rate)  
core.draw calls-> level.draw calls-> entities.draw

And the entities know the details of everything in the level, which is useful for abilities which alter the level.


## Notes
So the tricky thing is that the main menu to select stuff will need a core, and the physical engine needs a core. Theoretically it should be simple to implement if the level can contain either core.

Core_Menu -> checks for mouse clicks on buttons

Core_Physics -> does physics stuff

So different games will have different Core_Physics overriding classes? Like Core_Physics_Space?

More thought should be done on this.