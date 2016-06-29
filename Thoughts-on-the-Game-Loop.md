## Program Flow
Program begins, settings loaded from save file, frame is created, panel for drawing is created ->

This will all be in one thread, happening in sequence. This thins out the complexity of everything involved. Since this is just a 2D engine, modern processors will be plenty fast enough to run the program at a reasonable rate.

>(Before actions)  
>main.processinput calls-> level.processinput calls-> entities.processinput
>
>(At a certain rate)  
>main.actions calls-> level.actions calls-> entities.actions
>
>(At a possibly different rate)  
>main.draw calls-> level.draw calls-> entities.draw

And the entities know the details of everything in the level, which is useful for abilities which alter the level.

Meanwhile all of this game processing is happening, a thread for networking needs to be taking care of receiving/sending signals to and from the server. All current game data should be drawn from some sort of running instance, and things are updated as SMALL updates are received -- rather than reading from a file every single iteration of the loop.

A thread for audio will also be running, but this shouldn't be very difficult. There will most likely be an audio runnable thread that takes in a string (for an audio file path) as input and starts a thread to play the sound. Nothing too complex.

With all of this said, there will need to be careful control of the rate at which the game processes run, and the rate at which the screen is rendered. Players will surely like to have an option for fps, so this should be taken into consideration.


## Notes
So the tricky thing is that the main menu to select stuff will need an engine, and the physical engine needs an engine. Theoretically it should be simple to implement if the level can contain any  sub-engine.

>Core_Menu -> checks for mouse clicks on buttons  
>Core_Physics -> does physics stuff  

So different games will have different Core_Physics overriding classes? Like Core_Physics_Space?

More thought should be done on this.