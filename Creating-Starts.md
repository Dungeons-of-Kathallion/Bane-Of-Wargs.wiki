## Introduction
The `start.yaml` file is the most important file of a plugin, it's the root of the lore. This file is filled in with the attributes that the player will have when starting the game using your plugin.
This attributes are the items, the gold, the mounts that the player owns, the health and max health, the starting location etc...
Some of these attributes are not required but most of them are required, even if they are not filled.

## Full Explanation

Here is the `start.yaml` file syntax.
```yaml
cheat: <digit>
health: <digit>
armor protection <num>
current mount: <mount uuid> # if you want none, put ' '
agility: <num>
gold: <num>
held item: <item name> # if you want none, put ' '
held chestplate: <item name> # if you want none, put ' '
held boots: <item name> # if you want none, put ' '
held leggings: <item name> # if you want none, put ' '
held shield: <item name> # if you want none, put ' '
inventory slots: <digit>
inventory slots remaining: <digit>
elapsed time seconds: <num>
elapsed time game days: <num>
attributes: <list> # if you want none, put "- None" in the list alone
orders: # if you want none, put "None: none" in the orders dict
  <order uuid>:
    paid gold: <num>
    ordered weapon: <item name>
    ordered day: <digit>
    ordered blacksmith: <map zone name>
    time needed: <digit>
    has taken back order: <false | true>
mounts: # if you want none, put "None: none" in the mounts dict
  <mount uuid>:
    deposited day: <digit>
    is deposited: <false | true>
    level: <num>
    location: <pointx>
    mount: <mount type>
    name: <moun nick>
    stats:
      agility addition: <num>
      resistance addition: <num>
start dialog:
  dialog: <dialog name>
  heard start dialog: <false | true>
heard dialogs: <list> # if you want none, put "- None" in the list alone
used keys: <list> # if you want none, put "- None" in the list alone
visited zones: <list> # if you want none, put "- None" in the list alone
met npcs names: <list> # if you want none, put "- None" in the list alone
visited points: <list> # if you want none, put "- None" in the list alone
enemies list: <list>  # if you want none, put "- None" in the list alone
inventory: <list> # if you want none, put "- None" in the list alone
max health: <digit>
x: <digit>
xp: <num>
y: <digit>
taken items: <list> # if you want none, put "- None" in the list alone
defeated enemies: # if you want none, put "- None" in the list alone
met npcs: # if you want none, put "- None" in the list alone
```

