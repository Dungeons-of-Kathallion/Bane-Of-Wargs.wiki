# Table Of Contents

* [Introduction](#introduction)
* [Basic Events Characteristics](basic-events-characteristics)

## Introduction

Events are a key part of Bane Of Wargs. They're used to make the plot progress and enable [missions](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Missions) and [dialogs](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Writing-Dialogs) to have more possibilities. Events are located in the [`data/events.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/events.yaml) data file. You can find many examples of events [here](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/events.yaml). Events are invisible from the player, unlike [missions](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Missions), but they do affect the player and the game as much as them. The goal of events is to trigger specifics actions, only if the player meets all the required conditions: for example, only if the player is at a specific [map zone](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Zones) or at a specific date.

Events are often used within [missions](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Missions), to make it progress and also make it more complex. Events can have two state: offered or done. Note that some events can be triggered at an infinite amount and others an unique time.

```python
Test Event:
  repeat: False
  source:
    map zone:
    - Badlands
    - Gerud Desert Valleys
    date: 09-04-1192
  actions:
    run dialog: "Test Dialog"
```

This event will be triggered if the player is present in the [map zone](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Zones) "Badlands" or "Gerud Desert Valleys", at any time of the date of 4th September, year 1192. When triggered, it'll run the [dialog](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Writing-Dialogs) "Test Dialog". Events can become very complex and you'll see on the game vanilla data that events and missions work together and are dependent to each others in the plot. Here's a full definition of an event.

```html
<event id>:
  repeat: <true | false(bool)>
  source:  # you can actually use multiple keys and it'll still work
    map point: <map point ids(list)>
    map zone: <map zone ids(list)>
    region: <map zone types(list)>
    date: <MM-DD-YY(str)>
  actions:
    run dialog: <dialog id(str)>
    add attributes: <custom attributes(list)>
    give item: <item ids(list)>
    remove item: <item ids(list)>
    player health: <health change(int)>
    player gold: <gold change(float)>
    player exp: <exp change(float)>
    use drink: <drink ids(list)>
    add to diary:
      known zones: <map zones id(list)>
      known enemies: <enemies id(list)>
      known npcs: <npcs id(list)>
    remove to diary:
      known zones: <map zones id(list)>
      known enemies: <enemies id(list)>
      known npcs: <npcs id(list)>
    run scripts:
      - script 0:
        arguments: <arguments(list)>
        script name: <script in scripts dir(str)>
      - script 1:
      [...]
```

# Basic Events Characteristics