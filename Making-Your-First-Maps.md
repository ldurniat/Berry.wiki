NOTE: This tutorial is based on project [lime-tutorials](https://github.com/anthonymoralez/lime-tutorials).

Being able to make a map in Tiled and load it up in Berry is the most important aspect and luckily it is very simple.

### Step 1: Download and install Tiled

Tiled is completely free and can be downloaded from [here](http://www.mapeditor.org/). Please note, I am not in any way connected to the developers of Tiled, if you experience a bug with it feel free to email me however don?t be suprised if I simply put you in contact with them.

After downloading the package simply install it like any other program and start it up.

### Step 2: Create a new map

Selecting *File >> New >> New Map* will bring up the following window:

![New Map](https://i.imgur.com/r3ugftK.png)

Leave the Orientation as `Orthogonal`, while setting the Map Size to Width `40` and Height `25` and the Tile Size to Width `32` and Height `32`. Before you create a new map you must ensure your map will be in the correct format, currently Berry supports *XML* and *CSV*. Orthogonal maps are the easiest to create and are used for plenty of game types to keep you occupied at present. The Tile Size is measured in pixels while the Map Size is measured in tiles, so we are creating a map that is `1280` wide pixels and `800` pixels high.

After clicking OK you should find your screen now looks something like this:

![Empty Map](https://i.imgur.com/i2VBIEU.png)

### Step 3: Add a tileset

Tilesets are the building blocks of your map, in Corona they are implemented as sprite sheets. You can have as many tilesets as you like all with different source images. External tilesets are not supported. 

To get you started, here is a sample tileset provided by [Game Art 2d](https://www.gameart2d.com/freebies.html) for use in these tutorials. Simply download it and save it in the root of your games directory.

To add one, simply select *Map >> New Tileset* to bring up the following window:

![New Tileset](https://i.imgur.com/ye5Pcfa.png)

Now hit Browse? and select that file. Once selected make sure Tile Width and Tile Height are both `130` (measured in pixels) and both Margin and Spacing is set to `2`. Now just hit the OK button.
When you have done this you will notice you have a new tileset located in the bottom right of Tiled.

![Tileset in Tiled](https://i.imgur.com/ZhXRZ9L.png)

### Step 4: Add your tiles

With your tileset loaded into Tiled your next step is to actually add your tiles, you do this by drawing them in. You have two brush types at your disposal, *Stamp* and *Fill*, for now simply leave it on Stamp like in the picture below.

![Brushes](https://i.imgur.com/nS3IP1S.png)

To draw a tile you first have to select it, to do so just tap it in the tileset and then just tap in the dotted grid to draw it.
Try creating a map that looks something like this:

![Finished Map](https://i.imgur.com/q62SRNC.png)

### Step 5: Save the map

Once you are happy with your creation you should go ahead and save it, naturally you should be doing this often as per any computer work.

![Preferences](https://i.imgur.com/q0m9zpm.png) 


Map need to be saved in *JSON* format. For now Berry supports only one type of files.

### Step 6: Load your map in Berry

The actual loading of your map is very simple, first off make sure you have actually placed the Berry folder in your games directory and then include the library as usual:

```lua
berry = require( 'pl.ldurniat.berry' )
```

Note: the berry variable should be global as you see here, not local.

Now load up your map data:

```lua
local map = berry.loadMap( 'map_name.json', 'path/to/images' )
```

Second argument is optional.
After loading up your map you will not have any visual objects created, this allows you to load up multiple maps at once yet only creating the visual data later one at a time, to actually create the visual representation simply use the next line of code:

```lua
local visual = berry.createVisual( map )
```

![Complete](https://i.imgur.com/2U6tdQi.png)

Please remember to update your orientation settings in your build.settings file as this map has been designed for landscape screens.

### Step 7: Bask in your awesomeness

Congratulations, you just made your first mobile capable tile map! Does it give you a warm and fuzzy feeling inside? No? Then check out the second tutorial to add a bit more excitement to your map.

Resources: [Tiled-map-for-Berry](https://github.com/ldurniat/Tiled-map-for-Berry).