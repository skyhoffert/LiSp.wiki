The loop of the program will probably differ from this, especially if it incorporates multi-threading, but this is roughly what needs to happen each loop of the game.


## Program Flow
Program begins, settings loaded from save file, frame is created, panel for drawing is created ->

This will all be in one thread, happening in sequence. This thins out the complexity of everything involved. Since this is just a 2D engine, modern processors will be plenty fast enough to run the program at a reasonable rate.

>(Before actions)  
>core.processinput calls-> level.processinput calls-> entities.processinput
>
>(At a certain rate)  
>core.actions calls-> level.actions calls-> entities.actions
>
>(At a possibly different rate)  
>core.draw calls-> level.draw calls-> entities.draw

And the entities know the details of everything in the level, which is useful for abilities which alter the level.

With all of this said, there will need to be careful control of the rate at which the game processes run, and the rate at which the screen is rendered. Players will surely like to have an option for fps, so this should be taken into consideration.


## Notes
So the tricky thing is that the main menu to select stuff will need an engine, and the physical engine needs an engine. Theoretically it should be simple to implement if the level can contain any  sub-engine.

>Core_Menu -> checks for mouse clicks on buttons  
>Core_Physics -> does physics stuff  

So different games will have different Core_Physics overriding classes? Like Core_Physics_Space?

More thought should be done on this.