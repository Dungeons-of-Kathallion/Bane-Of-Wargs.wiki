# Table Of Contents

* [Introduction](#introduction)
* [Text Replacements](#text-replacements)
* [Basic Mission Characteristics](#basic-mission-characteristics)
* [Conditions](#conditions)
* [Triggers](#triggers)

## Introduction

Missions are a key part of Bane Of Wargs. They're used to make the plot progress and enhance role-playing opportunities for the player. Missions are located in the `source/mission.yaml` data file. You can find examples of mission [here](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/mission.yaml). Missions are simple: they have a name, a description (that are displayed in the player 'tasks' diary section) but also optionally deadlines or stopovers. Missions can be set to be triggered only if the player has certain conditions.
They can also display dialog, give/remove gold or add experience to the player on certain missions conditions. You can check the [Gameplay Guide](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide) wiki page to understand the mission functionalities.

Missions can have 1 of these three states: offered, active or done. Every missions are unique but can be named the same, because of the `name` attribute. The simplest possible mission is as follow:

```python
Test Mission:
  name: "Test Mission"
  source: 7
  destination: 15
```
This mission will appear while being on map point `point7` and will be completed while being on map point `point15`. To make it more interesting, you can add a `description` attribute that will be displayed in the player check his tasks in his diary and add a new dictionary `on complete` with a `dialog` key, to make the mission display a [dialog](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Writing-Dialogs) when completed.

```python
Test Mission:
  name: "Test Mission"
  description: "This is your first mission. Go to $destination."
  source: 7
  destination: 15
  on complete:
    dialog: "Generic Mission completion dialog"
```
Now, let's give the player more interesting role-playing by paying him when he completes the mission and show a dialog when the mission gets offered to the player.

```python
Test Mission:
  name: "Test Mission"
  description: "This is your first mission. Go to $destination."
  source: 7
  destination: 15
  on complete:
    dialog: "Generic Mission completion dialog"
    payment: 17.6
  on offer:
    dialog: "Generic Mission offering dialog"
```
Now, let's add some completion and offering conditions.

```python
Test Mission:
  name: "Test Mission"
  description: "This is your first mission. Go to $destination."
  source: 7
  destination: 15
  to offer:
    visited locations:
    - 12
    - 4
  to complete:
    player attributes:
    - has visited Cocorico Village
  on complete:
    dialog: "Generic Mission completion dialog"
    payment: 17.6
  on offer:
    dialog: "Generic Mission offering dialog"
```
And so on. Missions can become very complex and you'll see on the game vanilla data that dialogs and missions work together and are dependent to each others in the plot. Here's a full definition of a mission.

```html
<name>:
  name: <real name>
  description: <description>
  deadline: <number of days>
  stopover: <stopover point>
  source: <source point>
  destination: <destination point>
  to <offer | complete | fail>
    player attributes: <list of custom attributes>
    visited locations: <list of map points>
    known enemies: <list of enemies>
    known zones: <list of zones>
    known npcs: <list of npcs>
  on <offer | complete | fail>
    dialog: <dialog to display>
    payment: <gold payment>
    fine: <gold fine>
    exp addition: <experience addition>
```

## Text Replacements

[Text replacements](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Text-Replacements) are special tags, beginning by a `$` character. These tags are used in dialogs phrases and mission descriptions. Once a dialog phrase or a mission description is displayed, each of these tags will be replaced by its corresponding value. You can find every text replacements at the [text
