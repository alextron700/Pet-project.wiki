Welcome to the Pet-project wiki!
# QUICK-REFERENCE GUIDE:
A lightweight integer coordinate system that keeps track of positions and 2D indices so you don't have to. 
Pos example = Pos(40,20);
Pos(int X,int Y) - A 2D, integer coordinate system
unit conversions:
- Static tilesToPixels() and pixelsToTiles()
- Operator- returns a struct called distances with int XDiff, int Ydiff and Euclidean distance.
- m_x and m_y: coordinate components
---------------------------------
A Full-color 8-bit per channel pixel with position information.
PIxel Example.getRed();
Pixel(int R, int G, int B,Pos)
Inherits from Pos, has full 8-bit per channel color
- Change color - setNewRGB(R,G,B);
- compute transparency - blendAlpha(Pixel other, float alpha) Note: alpha should satisfy (alpha >=0.0 && alpha <= 1.0)
returns a struct called color, with properties int Red, int Green, int Blue, float transparency
- getRed(),getGreen(),getBlue() return each channel.
----------------------------------
An 8x8 collection of Pixel objects, which can be addressed individually. 
Tile(Pos GPos, bool isSprite, bool collidable = false)
an 8x8 collection of Pixel objects.
- void setPixel(Pos, Pixel) and Pixel getPixel(Pos) -> manipulates a tile's pixels
- Pos getGlobalPos(), bool getIsSprite(), std::vector<std::vector<Pixel>> getTileData() ->useful getters
- setNewGlobalPos() -> Don't use this if getIsSprite() returns true (it won't do anything). Sets the Tile's global position.

Please, read the documentation in the Tile class.
I advise against messing around with tiles before reading the tile class definition fully.
sincerely, the guy who made this code.
-----------------------------------
A collection of tiles, which can move independently from the background. 
Sprite() <- constructor
Sprite()
addTile(Tile, int),editTile(int X ,int Y,Pos,Pixel),getTile(int X, int Y),replaceTile(int X,int Y,tile) -> useful tile editing functions
- updateGlobalPos(Pos); Move A Sprite (don't call setNewGlobalPos() on individual tiles in Sprite!)
- getGlobalPos(); Where is a sprite
---------------------------------
Represents the entire drawable area of the console window. NOTE: Screen can also contain the entire loaded area, which is reccommended for scrolling purposes.
Screen
WARNING! There should be exactly ONE (1) instance of Screen! A Screen is memory intensive, taking up no less than 1.15MB per instance.
-setTile(Pos,Tile) getTile(Pos)
Call the following per frame:
1) applyScrollDiff() <- applies scrolling offsets to the screen, for normal 2D scrolling.
2) compositeSprite() <- draws a single sprite to the screen at its current position.
3) resetCompositing() <- clears all composited sprites from the screen. THIS SHOULD BE THE LAST STEP IN YOUR RENDERING CYCLE BEFORE THE NEXT FRAME STARTS.
MODE 7: you can apply 2D affine transformations to the screen. use the functions below as you deem appropriate.
Mode7transform() - applies a 2D affine transformation matrix to a pos. 
applyEffects() <- applies an effect to a pixel (For per-pixel effects)
renderTransformedTile() <- This actually draws a tile, transforming all the pixels. ( for per-tile effects)
multiThreadedRender() <- Call this to render the screen with multithreading!  (applies effects to the whole screen)
--------------------------------
A Sprite you can ANIMATE!
IndexedSprite() inherits from Sprite
- getCurrentFrame()
- setCurrentFrame(vector<Pos>)
- setupFrame() <- this is what you should call once per frame of animation.
---------------------------------
A Sprite that has health points and collision detection. Inherits animation abilities from IndexedSprite. 
Entity(int HP) inherits from IndexedSprite.
- setHP(int HP);
- getHP();
- setCollision(bool); Entity instances are collidable by default!
- bool checkCollision(Tile) slower, more thorough collision check
- Pos calcPhysics(Pos gravVector, std::map<Pos,Tile>) attempts to move an entity in the direction, given. returns the new position if it succeeds
returns the current position if it can't.
- addAnimation(std::vector<std::vector<Pos>>)
- editAnimation(int, std::vector<std::vector<Pos>>)
- setCurrentAnimIndex(int)
- advanceOneFrame() <- Call This
- applyFrame() <- and this together
-------------------------------
 A Useful tool for defining an int-addressable color pallette for everything to use. Makes defining tiles way easier.
UniversalColorPallette
This is for faster drawing within the limitations of ncurses. There should only be one instance of UniversalColorPallette
useLookup(int) - search for something
getRegistry(bool) - the bool is to determine if it's in render mode
For semantic reasons, please only have one instance. 
-------------------------------
Other Useful functions:
- Tile buildSpriteTile(Tile&,std::vector<std::vector<int>>,std::map<int,Pixel>)
- charLookup(char) // for rendering text in the screen!
- drawText(Tile&,std::vector<std::vector<int>>,Pixel)
for an idea of how this works, consult systemsCheck()
-----INSTRUCTIONS, for Visual studio on windows 11 for x64-------
The procedure may vary for other OSs and compilers, and non-x64 machines
Should your situation not match these, Consult google for an appropriate procedure.
1) click Build -> Build 
2) go to C:\Users\[Your username]\source\repos\thePetProject\x64\Debug and verify there is a .exe file there. 
3) open up powershell. Go (ctrl + ,) Or open settings, then go to startup, and set "Launch Size" to 256 x 224.
4) close powershell, and then re open it. 
5) Execute this command: cmd /c "C:\Users\[Your username]\source\repos\thePetProject\x64\Debug\The Pet project.exe"
Notable events:
1.5.0: The Pixel definition Shift
1.5.6: Versions after this will now be under the 2.x banner. 
2.2.6: discovery of a better way, and adoption of 3.x 
3.0.x: >=1 fps