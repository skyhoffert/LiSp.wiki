## Take-aways from Research

So there are a lot of amateur game developers out there asking about graphics and the most efficient methods of loading / displaying to the screen. Overall, it seems as though OpenGL is a safe bet for everything we are planning on doing. It will take advantage of the GPU and allow great appearances and thorough customization.

I think it is a safe bet to go with JOGL.

## But how will we render?

Again through research and thinking about my experience with other Java games -- notably 'Minecraft' -- sprite sheets are a good way to go. If we have sprites / animations for each element that can be loaded into RAM during a loading screen, that will allow easy access to those images when drawing to the screen. Instead of having one large sprite sheet, there should be dozens of sprite sheets for different elements. This makes selection during the loading screen easier, saves space in the RAM, AND allows for easier additions to the game! If we want a new element, just add some classes and a sprite sheet :)    
Also, still keep in mind having mod support.