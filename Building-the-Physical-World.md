Being able to include Coronas physics features in your map is both fun and easy, at the time of writing there are two ways to do so and more will be added at a later time.

This tutorial is going to deal with the first method, using tile properties just like we did in the previous tutorial [Taking Advantage of Properties](https://github.com/ldurniat/Berry/wiki/Taking-Advantage-of-Properties).

### Step 1: Creating your properties

The first thing you will need to do is decide which tile you want to add physics too, I have decided to use the big ice box tile. Now just bring up the Property window as before and add a `hasBody` property like this:

![Body Property](https://i.imgur.com/WFlQ4Ri.png)

This is the only property that you need to give this tile physics properties, now just add at least one of those tiles into your map.

![Tile In Map](https://i.imgur.com/yz1wMte.png)

### Step 2: Building your world

If you ran your map now nothing new would happen apart from having a random red tile just floating there staring at you, what we need to do is build the world. This can be done in one line of code placed sometime after you have created your visual, like this:

`berry.buildPhysical( map )`

Now run your game and notice your new tile fall according to gravity, nice and simple. You will also notice that your tile will fall off the map and just keep going like the little trooper that it is, what we need is to add some collisions for those platforms. We will do this in a later tutorial after we have covered Objects.

What you can do now to have a play is add any Corona physics properties to your tile, like so:

![More Properties](https://i.imgur.com/YXyOMTp.png)

Using the property of `bodyType` with the value of static on the platform tiles in your tileset you would be able to give the rest of your world some collision, however in a later tutorial we will see how this can be acomplished easier and more efficiently.