Welcome to the Pet-project wiki!
QUICK-REFERENCE GUIDE: 
Pos(int X,int Y) A 2D, integer coordinate system
unit conversions:
* Static tilesToPixels() and pixelsToTiles()
* Operator- returns a struct called distances with int XDiff, int Ydiff and Euclidean distance.
* m_x and m_y: coordinate components

***
 
Pixel(int R, int G, int B,Pos)
Inherits from Pos, has full 8-bit per channel color
* Change color - setNewRGB(R,G,B);
* compute transparency - trueAlpha(Pixel other, float alpha) Note: alpha should satisfy (alpha >=0.0 && alpha <= 1.0)
returns a struct called color, with properties int Red, int Green, int Blue, float transparency
* getRed(),getGreen(),getBlue() return each channel.

***

Tile(Pos GPos, bool isSprite, bool collidable = false)
an 8x8 collection of Pixel objects. 
*void setPixel(Pos, Pixel) and Pixel getPixel(Pos) -> manipulates a tile's pixels 
*Pos getGlobalPos(), bool getIsSprite(), std::vector<std::vector<Pixel>> getTileData() ->useful getters
*setNewGlobalPos() -> Don't use this if getIsSprite() returns true (it won't do anything). Sets the Tile's global position. 

Please, read the documentation in the Tile class. 
I advise against messing around with tiles before reading the tile class definition fully. 
sincerely, the guy who made this code. 

***

Sprite()
addTile(Tile, int),editTile(int X ,int Y,Pos,Pixel),getTile(int X, int Y),replaceTile(int X,int Y,tile) -> useful tile editing functions
* updateGlobalPos(Pos); Move A Sprite
* getGlobalPos(); Where is a sprite

***

Screen
WARNING! There should be exactly ONE (1) instance of Screen! A Screen is memory intensive, taking up no less than 1.15MB per instance.
(at draw time that minimum can go up to 4.7MB).
* setTile(Pos,Tile) getTile(Pos)
when it's time to draw a frame, call the following IN ORDER!
1) setNewScrollOffset(Pos) (OPTIONAL, but call before the end of game logic)
2) compositeSprite(Sprite) (Call for every Sprite, IndexedSprite and Entity in the loaded area!)
3) drawScreen();
4) resetCompositing();


***

IndexedSprite() inherits from Sprite
* getCurrentFrame()
* setCurrentFrame(vector<Pos>)
* setupFrame() <- this is what you should call once per frame of animation.

***

Entity(int HP) inherits from IndexedSprite.
* setHP(int HP);
* getHP();
* setCollision(bool); Entity instances are collidable by default!
* bool checkCollision(Tile) slower, more thorough collision check
* Pos calcPhysics(Pos gravVector, std::map<Pos,Tile>) attempts to move an entity in the direction, given. returns the new position if it succeeds
returns the current position if it can't. 
* addAnimation(std::vector<std::vector<Pos>>)
* editAnimation(int, std::vector<std::vector<Pos>>)
* setCurrentAnimIndex(int)
* advanceOneFrame() <- Call This
* applyFrame() <- and this together

***

Other Useful functions:
* Tile buildSpriteTile(Tile&,std::vector<std::vector<int>>,std::map<int,Pixel>)
* charLookup(char) // for rendering text in the screen!
* drawText(Tile&,std::vector<std::vector<int>>,Pixel)
for an idea of how this works, consult systemsCheck()
TileRef is a source for every Tile the Screen class uses.
This is hopefully enough to get you started! Should you need further information, refer to class definitions
Notable events:
1.5.0: The Pixel definition Shift
1.5.6: Versions after this will now be under the 2.x banner. 
2.2.6: discovery of a better way, and adoption of 3.x 
3.0.x: >=1 fps