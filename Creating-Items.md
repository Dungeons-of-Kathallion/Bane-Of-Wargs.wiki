# Table Of Contents

* [Introduction](#introduction)
* [Items Category](#items-categories)
  * [Weapons](#weapons)
  * [Armor Pieces](#armor-pieces)
  * [Consumables](#consumables)
  * [Utilities](#utilities)
  * [Bags](#bags)
  * [Fishing Rods](#fishing-rods)
  * [Lures](#lures)
  * [Food](#food)
  * [Keys](#keys)
  * [Notes](#notes)
  * [Maps](#maps)
  * [Metals](#metals)
  * [Primary Materials](#primary-materials)
  * [Misc](#misc)


## Introduction

Items are the key part of the gameplay. With no items, nothing would be really interesting when playing. There are many different type of times, which are called category, and each of these categories have different required and optional attributes that are defined in the item yaml data.

Items are found in the [`data/items.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/tree/master/data/items.yaml) file, and are stored by category order. The item category also explicitly tells what is the items for and how to should be used. Some items like [weapons](#weapons) or [armor pieces](#armor-pieces) can modify the player stats/attributes but other items like [utilities](#utilities) can be used to do such actions like displaying the map. So, items are very varied and it'll take some time to learn them all.
You can check the [Gameplay Guide](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide) for more information about gameplay uses of different items.

Note that you can find further information at the [Battle Fights Stats](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Battle-Fight-Stats) wiki page.

# Items Categories

As said sooner, items are classed in categories depending on their use, need or gameplay actions. Depending on the category, yaml data can be a lot different but, each item that are from any category have at least these following attributes in common:
```html
<item id>:
  type: <item category(str)>
  description: <a short description of the item(str)>
  gold: <the value in gold of the item(float)>
  fishing weight: <fishing weight(int)>  # not required
```

There are currently 13 different categories of items in the game:

- `Weapons` // items that are equipped in the main hand and have damage stats etc.
- `Armor Pieces` // items that add armor protection when equipped. Can be chestplates, leggings, boots or shields.
- `Consumables` // items like potions.
- `Utilities` // items that have special actions like the map.
- `Bags` // items that increase the player's inventory size.
- `Fishing Rods` // items that allow the player to go fishing.
- `Lure` // goes with fishing rods in order to go fishing.
- `Food` // items that heal some health.
- `Keys` // items that unlock new places of the map.
- `Notes` // items that just display text.
- `Maps` // items to display an ASCII art.
- `Metals` // items that are used to upgrade equipment.
- `Primary Materials` // items that are used to upgrade equipment.
- `Misc` // random items like bones or wooden sticks.

Each item categories have all 2 attributes in common:

the `gold` attribute, which defines the price of the item, and the `thumbnail` attribute, which defines the ASCII art of the item. Here's how the `thumbnail` attribute should be defined:

```yaml
[...] # other keys
thumbnail: |
  ╔════════════════════════════╗
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ║                            ║
  ╚════════════════════════════╝
```

In the box, you'll put the ASCII art with [yaml data color codes](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Data-Color-Codes) if you wish. Note that if you don't want to follow the vanilla art charts, you can use any kind of box with any width and height you if want. Note that as [map zones](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Zones), you can also use the `thumbnail raw` key to save the ASCII art without the yaml data color code. Find a complete guide to items ASCII art [here](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-ASCII-Art-Items).

## Weapons

There's two main type of weapons: generic weapons and upgrade-able weapons. Upgrade-able weapons often use a special yaml attribute called ['yaml anchors'](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Anchors). We will go trough one by one every attributes that an weapon can have and should have.

```html
display name: <name displayed(str)>
```
This defines the visual in-game name of the weapon.

---

```html
upgrade tier: <tier(int)>
```
This integer can go up to any number. You'll still need to have this key if your weapon is not upgrade-able, just leave it at 0.

---

```html
type: "Weapon"
```
This just tells the game it's a weapon.

---

```html
damage: <damage dealed(int)>
```
This defines the maximum amount of damage this weapon can deal (without taking in count the critical hit stat). The formula using to calculate the random damage while in a battle is: 
```python
player_damage = random.randint(1, int(item[player["held item"]]["damage"]))
```
so the damage is randomized from 1 to the damage defined in the weapon dictionary.

---

```html
defend: <defend stat(int)>
```
This defines the maximum amount of health you can gain when defending in a fight. When defending in a fight, the player's health get added a certain amount of health, defined by this formula:
```python
defend += random.randint(0, int(item[player["held item"]]["defend"])) * player_agility
```

---

```html
agility: <agility stat(float)>
```
This is how many agility this item adds. You often see values around `.1` to `.2` for generic swords, `.04` for heavy weapons and `.35` for agile and light weapons. The agility defines how much well you can defend and how much well you can dodge an enemy attack or run away. Here is the used formulas:

- defend formula
```python
defend += random.randint(0, int(item[player["held item"]]["defend"])) * player_agility
```
- dodge formula
```python
if round(random.uniform(.30, enemy_agility), 2) > enemy_agility / 1.15:
  player_dodged = True
```
- run away formula
```python
if player["agility"] / round(random.uniform(1.10, 1.25), 2) > enemy_agility:
  print("You succeeded in running away from your enemy!")
  fighting = False
```

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
critical hit chance: <critical hit chance percentage(float)>
```
This defines the chance of dealing a critical hit to your enemy. This is a value between 0 and 1, making it a percentage.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description for the item. Will be displayed on the player's inventory management UI.

---

```html
for this upgrade: <list of items ids(list)>
- <item id(str)>
[...]
```
This is the list of the required items to upgrade up to the current weapon upgrade tier defined.

## Armor Pieces

Armor pieces are items that are equipped to add protection stats, that lower the damages taken by the player. There is 4 different sub-categories of armor pieces:
- Armor Piece: Chestplate
- Armor Piece: Leggings
- Armor Piece: Boots
- Armor Piece: Shield

Like weapons, armor pieces are upgrade-able and they often use ['yaml templates'](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Templates). We'll go through every attributes armor pieces can have and should have.

```html
display name: <name displayed(str)>
```
The visual name of the item. Is displayed on the player's inventory management UI.

---

```html
upgrade tier: <tier(int)>
```
This integer can go up to any number. You'll still need to have this key if your armor piece is not upgrade-able, just leave it at 0.

---

```html
type: <Armor Piece: <Chestplate | Leggings | Boots | Shield>(str)>
```
This basically defines which equipment slot this armor piece will use.

---

```html
armor protection: <protection stat(float)>
```
This attributes lower the player's taken damage. Here is the formula used:

```python
damage = random.randint(enemy_min_damage, enemy_max_damage) - player_defend * (
  player_armor_protection * round(
    random.uniform(.50, .90), 1
  )
)
```

---

```html
agility: <agility stat(float)>
```
This is how many agility this item adds. You often see values around `.1` to `.2` for generic swords, `.04` for heavy weapons and `.35` for agile and light weapons. The agility defines how much well you can defend and how much well you can dodge an enemy attack or run away. Here is the used formulas:

- defend formula
```python
defend += random.randint(0, int(item[player["held item"]]["defend"])) * player_agility
```
- dodge formula
```python
if round(random.uniform(.30, enemy_agility), 2) > enemy_agility / 1.15:
  player_dodged = True
```
- run away formula
```python
if player["agility"] / round(random.uniform(1.10, 1.25), 2) > enemy_agility:
  print("You succeeded in running away from your enemy!")
  fighting = False
```

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
for this upgrade: <list of items ids(list)>
- <item id(str)>
[...]
```
This is the list of the required items to upgrade up to the current weapon upgrade tier defined.

## Consumables

Consumables are items that are consumed to gain health and sometimes, to gain extra max health bonuses and other effects. Check the [Gameplay guide](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide#inventory-management) to know the effects that exists. Even if consumables are often potions in the vanilla game data, you could also make a cooked beef item be a consumable, even if it should be more in the [food](#food) category. Note consumables visual name are the dictionary id, unlike [weapons](#weapons) and [armor pieces](#armor-pieces). Here are all the attributes that a consumable can have and should have:

```html
type: "Consumable"
```
Tells the game this is a item part of the 'Consumable' category.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
effects:
  - effect <digit in logical order starting from 0(int)>:
    type: <effect type(str)>
    [...] # specific effect keys
```

This defines each effect this consumable will apply when consumed. Here, you'll define every effect in order with a `effect <int>` key where <int> can go from 0 to 120 and is in logical order. In this dictionary, you'll enter the type of the effect, and its keys/parameters. You can find every effect types at the [Effects Types](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Effects-Types) wiki page.

If you want this consumable to have no effect, put as a value `None` for the `effects` key.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the consumable. Is displayed on the player's inventory management UI.

## Utilities

Utilities are probably the most interesting items to develop. Utilities items are items that defines a special key, that when used in the main game loop, execute **your** custom scripts, making you able to really interact with the game's engine. Plus, you can ask for the game the yaml data files variables and the player' save variable, letting you really create cool stuff. Unlike other items explanations, here we'll do a step-to-step guide on how to create utilities items.

### Item Definition

First, like others items you'll create a new dictionary in the `item.yaml` file:

```html
type: "Utility:
key: <string of the text to enter to run the script(str)>
script name: <the name of the script you will create later(str)> # use '<name>.py'
gold: <price(float)>
arguments:  # not required
- <argument id(str)>
```
Note: you can find the possible arguments at [this wiki page](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Game-Re%E2%80%90Usable-Variables). Note that you can also import from your utility script a game's [source code](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/tree/master/source) class and then use its functions or static variables. If your script doesn't require any argument, don't put the `argument` key in the item definition. Find a full guide on custom scripting [here](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Custom-Scripting-Guide).

### Script

```python
def run(<arguments>):
  [...] # here you do all your code

# make the function run
run(<arguments>)
```

### Example

You can find an example of use cases [here](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/pull/30).

## Bags

Bags are special items that add additional inventory space to the player's inventory. They are basic items but also very important. Here are all the attributes that a bag item can have and should have:

```html
type: "Bag"
```
This tells the game it's a bag item.

---

```html
inventory slots: <slots(int)>
```
This is how much inventory slots will be added when having this item in the inventory. Note that because of the game engine, the bag itself takes an inventory slot. So if a bag have a key `inventory slots` of a value of 6, it will actually only add 5 inventory slots, so keep that in mind.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the item. Is displayed on the player's inventory management UI.


## Fishing Rods

Fishing rods are utilities item -- though not [utilities](#utilities) type of item -- that allow the player to go fishing at map point close to a sea or lake map zone. Fishing rods define how fast fish are caught, and also how easy it's to catch a fish without losing it. Though, fishing rods must be combined with a lure in the [fishing ui](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide#fishing) for in order to work. Here are all the attributes that a bag item can have and should have:

```html
type: "Fishing Rod"
```
This tells the game it's a fishing rod item.

---

```html
speed coefficient: <coefficient(float)>
```
This is how fast a fish come to be caught. E.x. If this value is set to 1.5, then it'll 150% faster than normal. Be aware that this is combined with the lure's speed coefficient.

---

```html
rod strength: <coefficient(float)>
```
This is how much of weight of fish the rod can catch without possibly losing the fish. A lower strength is between .3/.45, a medium one between .5/.7 and a higher is between .75/1.15.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the item. Is displayed on the player's inventory management UI.

## Lures

Lures are items that're combined with a fishing rod in the [fishing ui](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide#fishing), so to catch fish. Lures define how fast fish is caught and which type of fishes are more likely to be caught rather than others. Here are all the attributes that a bag item can have and should have:

```html
type: "Lure"
```
This tells the game it's a lure item.

---

```html
speed coefficient: <coefficient(float)>
```
This is how fast a fish come to be caught. E.x. If this value is set to 1.5, then it'll 150% faster than normal. Be aware that this is combined with the fishing rod's speed coefficient.

---

```html
preferred types: <list of items id(list)>
```
This is the list of type of fishes that are more likely to be caught using this lure. Here you will put id of items you want to be more likely to be caught, whether they're foods, fishes or chestplates! Note that it's the map zone you're fishing in that defines the items you can catch when fishing.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the item. Is displayed on the player's inventory management UI.

## Food

Food items are crucial to the player, restoring his health for a small cost, compared to [consumables](#consumables). Food items have basically the same attributes as [consumables](#consumables), the only difference being is that food item are not named 'consumables' and that're no effects applied when consuming food items. Here are all the attributes a food item can have and should have:

```html
type: "Food"
```
This tells the game it's a food item

---

```html
max bonus: <max health addition(int)>
```
This is how much max health the player will gain after eating the item, either from the player's inventory management UI or in a battle. This field is not required.

---

```html
healing level: <health restoring(int)>
```
This defines how much health will be gained after eating this item. Can go through negatives values (why not?) to 999. When set to 999, it will set the player's health to its max health value.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the food. Is displayed on the player's inventory management UI.

## Keys

Keys are required items to access certain [map point](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Points), making them crucial to the gameplay. Keys have the most basic definition but at the same time very important. Here are all the attributes a key item can have and should have:

```html
type: "Key"
```
This tells the game it's a key item.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the key. Is displayed on the player's inventory management UI.

## Notes

Notes are useless items, but are used at papers found on the ground, that have text on it. This text in the description of the item, that can be read on the player's inventory management UI. Here are all attributes a note item can have and should have:

```html
type: "Note"
```
This tells the game it's a key item.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the note. Is displayed on the player's inventory management UI.

## Maps

Maps are useful items, that print to the UI a graphical map, that does not represent the map points, but only the representative map. Here are all attributes a map item can have and should have:

```html
type: "Map"
```
This tells the game it's a map item

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
map: <name of file in imgs directory(str)>
```
The name of the ASCII art file, without the `.txt` at the end, located in the `imgs/` directory. In this file you'll put the ASCII art that represents the map. Check the [Creating ASCII Art Map](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Map-Items-Displaying) wiki page to know what content to put into that file.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the map. Is displayed on the player's inventory management UI.

## Metals

Metals are items bought from forges, that are used to upgrade equipment, making them very valuable. Here are all attributes a metal item can have and should have:

```html:
type: "Metal"
```
This tells the game it's a metal item.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the metal. Is displayed on the player's inventory management UI.

## Primary Materials

Primary materials are similar to [metals](#metals) item, the only difference being is they're not metals. The other difference is that primary materials are not bought from forges but more often from blacksmiths or found on enemies. Here are all attributes a primary material item can have and should have:

```html:
type: "Primary Material"
```
This tells the game it's a primary material item.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the primary material. Is displayed on the player's inventory management UI.

## Misc

Misc items are items that don't fit into any categories, like bones or wooden sticks for example. Here are all attributes a misc item can have and should have:

```html:
type: "Misc"
```
This tells the game it's a primary misc item.

---

```html
gold: <base cost(float)>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
description: <a clear and concise description(str)>
```
A clear and concise description of the misc item. Is displayed on the player's inventory management UI.