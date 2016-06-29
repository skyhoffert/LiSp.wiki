The loop of the program will probably differ from this, especially if it incorporates multi-threading, but this is roughly what needs to happen each loop of the game.


Program begins ->

Settings loaded from settings file ->

Frame and drawing panel are created ->

Load images for main menu ->

Enter Menu Stage ->

Loop: Check for click on button -> render screen ->
OnClick: Change stage to whichever was selected

Load images for new stage ->

Enter new stage ->

Loop: physics -> render -> loop

