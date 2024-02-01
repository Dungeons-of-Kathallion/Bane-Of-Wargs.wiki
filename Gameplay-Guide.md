# Table Of Contents

* [Starting A New Game](#starting-a-new-game)
* [Things To Do On A Map Point](#things-to-do-on-a-map-point)
* [Player Stats](#player-stats)
* [Traveling](#traveling)
* [Inventory Management](#inventory-management)
* [Mount Management](#mount-management)
* [Tasks & Missions](#tasks-&-missions)
* [Diary](#diary)
* [Combat](#combat)
* [Upgrading Your Equipment](#upgrading-your-equipment)

In this gameplay guide, I'll go over how to start a new game and creating saves, loading plugins etc... Then what commands you can run while in a map point, what are the player stats, the some traveling tips & tricks. After, I'll go over inventory and mount management, after that tasks/missions, then some explanation of the diary and finally, the combat system and how to upgrade equipment.

# Starting A New Game

To start a new game, you'll need to create a new save. In order to do that, you need to first select the `Play Game` option on the game menu, then, select either `Play Plugin` or `Play Vanilla`, if you choose the `Play Plugin` option, you'll need to select a [plugin](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Mods). Then it will ask you what action you want to do, you can load a save if you've already created one, if you don't, then create a new save.

In the current version of Bane Of Wargs, the game is not saved automatically. Your save will be saved when exiting the game properly with the ['Q' command](#q-quit). The game also contains a backup of your save in case, in your save folder, located in your user's config folder. For linux users it's in the `~/.config/Bane-Of-Wargs/` directory.

# Things To Do On A Map Point

A [map point](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Points) is a specific point of the map, defined by `x, y` coordinates, letting the possibility to maps up to 128x128 wide (so up to 16,384 places to explore), and more in the future of the engine development. When you're in a map point, you have different things to do. Each map points have a particular map zone, and each map zone fits in a map zone type. To check if your current map zone is interactive (an hostel, a stable, a blacksmith, a forge etc...), you can check in the GUI if there is a `NEWS` tab. If there is one, it means your map zone is interactive and that you can do special actions on it.

While being at any map point, you can checkout the UI to get information about the place you're in (coordinates, map zone) but also your gold currency, your health, the current day time and also the directions you can go (north, south, east, west). Note that when at night, enemies will spawn upon you and may attack you, so be aware at night. Monsters will not spawn in interactive places like hostels for example.

To do any action on a map point, you'll enter what is called 'commands', which are a single capital key like 'Q', 'Y' for example. In this header, we'll go over every commands you can run and what is does. Note that when running commands, only the first letter you enter is taken in count, meaning that if you print 'East' instead of just 'E', it will still work.

## (N) North

If possible, this will move you one time to the north from your current coordinates. When moving northward you're going one time upper on the y coordinates: `x, y = x, y + 1`. Note that sometimes you'll need one or multiple [keys](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#keys) to enter a location; keys are generic items that are used to unlock new places.


## (S) South

If possible, this will move you one time to the south from your current coordinates. When moving southward you're going one time lower on the y coordinates: `x, y = x, y - 1`. Note that sometimes you'll need one or multiple [keys](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#keys) to enter a location; keys are generic items that are used to unlock new places.

## (E) East

If possible, this will move you one time to the east from your current coordinates. When moving eastward you're going one time upper on the x coordinates: `x, y = x + 1, y`. Note that sometimes you'll need one or multiple [keys](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#keys) to enter a location; keys are generic items that are used to unlock new places.

## (W) West

If possible, this will move you one time to the west from your current coordinates. When moving westward you're going one time lower on the x coordinates: `x, y = x - 1, y`. Note that sometimes you'll need one or multiple [keys](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#keys) to enter a location; keys are generic items that are used to unlock new places.

## Picking Up Item(s)

Sometimes, a message will appear telling you there is/are item(s) on the ground. To pick up that item(s), you just need to write the name of the item you want to pick in the command input. If you have enough inventory slots remaining, you'll be able to pick it up. If there's multiple items, you'll need to write the items names one by one.

## (D) Diary

The diary is an useful interactive menu where you can checkout the full information of every places, monsters or people you've encountered during your journey. You can also checkout your currently active [missions](#tasks-&-missions). When checking visited places, it will print the little ascii art, the name and the description of the place; if this place is an interactive one (an hostel, a stable etc...), it will print its location (x and y coordinates) and all its sales and buys. When checking for an encountered monster, it will print out its name ad plural name, its average damage and health, its agility, its possible item drops and the monster's description. It will also print out the enemy's ascii art. Finally, when checking out an NPC, it will print its ascii art, its name, its [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value), its sales and buys, and its description.

When checking for active [missions](#tasks-&-mission), it'll print out the mission's name, description, destination and stopovers.

## (I) Inventory

When executing that command, it'll at first print out the player's stats: its armor protection, its agility and its critical hit chance. Below that, you'll see what are your currents equipment: your held weapon, worn chestplate, worn leggings, worn boots and held shield. It'll after print all the items you currently own. You can checkout every item one by one by writing the item name as a command. Checkout the [inventory management part](#inventory-management) part of this guide to know more about what you can do in this menu.

## (Z) Map Zone Interaction

This command lets you interact with the current zone you're in. Only the following zones are interactive:

```
- hostel
- stable
- blacksmith
- forge
```

This commands lets you buy, sell items or drinks, but it also lets you train or deposit mounts in the case of the stable and sleep in the case of the hostel.

## (Y) Mounts

The 'Y' command lets you checkout all your current mounts statistics and location. When executing this command, it will at first print out your current ridded mount name and mount type (if you have one). It will after print out every mount you current own. You can write the name of one of your mount to examine it; by doing that, you'll see your mount ascii art, its given name, its mount type, its map location (x, y), its stats (level, agility addition and resistance addition), its feeding items (the items that can be used to feed that mount) and finally its description. In that menu, you can also rename or abandon the selected mount if you wish.

## (M) Map

Firs thing you need to know about this command, is that while the map item is present in most plugins, it is an utility item, that uses a custom script provided by the vanilla data. What all that means if that the 'M' may be common but it's not always in a plugin.

To use that command, you'll need need to have a `Map` item. When executing this command, it will print a map with all map points in the game data. The player's current map point is represented by a `¶` character, any other map points by a `█, ▓ or ▒` character, depending on the map zone. Not visited map points will be represented by a `#` character.

## (Q) Quit

This command simply close the game and export and backup your game to a save.

## Utilities Items Commands

Note that plugins have the ability to create [utilities items](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#utilities), that uses custom game commands to run custom actions. So if you're using a plugin, there may be more command than that available.

# Player Stats