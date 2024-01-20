# Table Of Contents

* [Introduction](#introduction)
* [Items Category](#items-category)
  * [Weapons](#weapons)
  * [Armor Pieces](#armor-pieces)
  * [Consumables](#consumables)
  * [Utilities](#utilities)
  * [Bags](#bags)
  * [Foods](#foods)
  * [Keys](#keys)
  * [Notes](#notes)
  * [Metals](#metals)
  * [Primary Materials](#primary-materials)
  * [Misc](#misc)


## Introduction

Items are the key part of the gameplay. With no items, nothing would be really interesting when playing. There are many different type of times, which are called category, and each of these categories have different required and optional attributes that are defined in the item yaml data.
Items are found in the [`data/items.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/tree/master/data/items.yaml) file, and are stored by category order. The item category also explicitly tells what is the items for and how to should be used. Some items like [weapons](#weapons) or [armor pieces](#armor-pieces) can modify the player stats/attributes but other items like [utilities](#utilities) can be used to do such actions like displaying the map. So, items are very varied and it'll take some time to learn them all.
You can check the [Gameplay Guide](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide) for more information about gameplay uses of different items.

# Items Category

As said sooner, items are classed in categories depending on their use, need or gameplay actions. Depending on the category, yaml data can be a lot different but, each item that are from any category have at least these following attributes in common:
```html
<item name>:
  type: <item category>
  description: <a short description of the item>
  gold: <the value in gold of the item>
```

There are currently 13 different categories of items in the game:

- `Weapons` // items that are equipped in the main hand and have damage stats etc.
- `Armor Pieces` // items that add armor protection when equipped. Can be chestplates, leggings, boots or shields.
- `Consumables` // items like potions.
- `Utilities` // items that have special actions like the map.
- `Bags` // items that increase the player's inventory size.
- `Foods` // items that heal some health.
- `Keys` // items that unlock new places of the map.
- `Notes` // items that just display text.
- `Metals` // items that are used to upgrade equipment.
- `Primary Materials` // items that are used to upgrade equipment.
- `Misc` // random items like bones or wooden sticks.

## Weapons

There's two main type of weapons: generic weapons and upgrade-able weapons. Upgrade-able weapons often use a special yaml attribute called ['yaml templates'](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Templates). We will go trough one by one every attributes that an weapon can have and should have.

```html
display name: <string>
```
This defines the visual in-game name of the weapon.

---

```html
upgrade tier: <integer>
```
This integer can go up to any number. You'll still need to have this key if your weapon is not upgrade-able, just leave it at 0.

---

```html
type: "Weapon"
```
This just tells the game it's a weapon.

---

```html
damage: <integer>
```
This defines the maximum amount of damage this weapon can deal (without taking in count the critical hit stat). The formula using to calculate the random damage while in a battle is: 
```python
player_damage = random.randint(1, int(item[player["held item"]]["damage"]))
```
so the damage is randomized from 1 to the damage defined in the weapon dictionary.

---

```html
defend: <integer>
```
This defines the maximum amount of health you can gain when defending in a fight. When defending in a fight, the player's health get added a certain amount of health, defined by this formula:
```python
defend += random.randint(0, int(item[player["held item"]]["defend"])) * player_fake_agility
```

---

```html
agility: <floating number>
```
This is how many agility this item adds. You often see values around `.1` to `.2` for generic swords, `.04` for heavy weapons and `.35` for agile and light weapons. The agility defines how much well you can defend and how much well you can dodge an enemy attack or run away.

---

```html
gold: <floating number>
```
This is the price in gold of the item. Note that this price vary following the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) from where you buy/sell it.

---

```html
critical hit chance: <floating number>
```
This defines the chance of dealing a critical hit to your enemy. Here is the formula used to calculate the critical hit chance:
```python
player_critical_hit_chance = round(
  player_critical_hit_chance / random.uniform(
    .03, player_critical_hit_chance * 2.8
  ), 2
)
```

---

```html
description: <string>
```
A clear and concise description for the item. Will be displayed on the player's inventory management UI.