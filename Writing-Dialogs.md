## Introduction

A 'dialog' is an game event stored in the [`dialog.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/dialog.yaml) file that displays text by paragraphs with a hand writing effect, which can be disabled in the game `preferences.yaml`. As well as displaying text, a dialog can modify some of the player attributes, add new ones, remove other ones. A dialog can also add custom attributes. For a dialog to be displayed, it has to be in a [point definition](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Points). A dialog can also be set so it is only activated if the player has or has not a custom attributes. The custom attributes are in the player save file.
Note that you can use [text replacements](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Text-Replacements) in the dialog data type.

An example of a map point that displays a dialog:

![Snap(3)](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/740e986c-3481-4c9f-870f-05ab517189a0)

And the "Palace Enter" dialog definition:

![Snap(2)](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/129fe124-a085-4c19-a002-7413887cc8f1)

When the player will enter this map point, the dialog will shown like that:

![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/ca2caf2c-304c-41ba-bde3-ce9fbfba5d8e)

And the player will have the `Kathallion Palace Butler Guy` npc added to its diary and he will be given `19` gold.

## Full Explanation
Here is a full example of a dialog definition:

```yaml
Test Dialog:
  to display:
    player attributes:
    - None
    visited locations:
    - None
    known enemies:
    - None
    known npcs:
    - None
  phrases:
  - "Paragraph 1"
  - "Paragraph 2"
  ...
  scene: <image name>
  use actions: <true | false>
  actions:
    add attributes:
    - None
    give item:
    - None
    health modification:
      diminution: 0
      augmentation: 0
      max health:
        diminution: 0
        augmentation: 0
    gold modification:
      augmentation: 0
      diminution: 0
    remove item:
    - None
    add to diary:
      known zones:
      - None
      known enemies:
      - None
      known npcs:
      - None
    remove to diary:
      known zones:
      - None
      known enemies:
      - None
      known npcs:
      - None
    use drink:
    - None
```

Full explanation of all attributes:
* to display:
  * `player attributes` // Here you will list all required custom attributes for this dialog to display.
  * `visited locations` // Here you will list all required map point id (the number) for the player to have visited for the dialog to display. (it will look in the save [`visited points`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Manually-Editing-Saves#visited-points) list)
  * `known enemies` // Here you will list all required enemies that the player have to already encountered for the dialog to display. (it will look in the save [`enemies list`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Manually-Editing-Saves#enemies-list) list)
  * `known npcs` // Here you will list all required npcs that the player have already encountered for the dialog to display. (it will look in the save [`met npcs names`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Manually-Editing-Saves#met-npcs-names) list)
* `phrases` // Here you will list all paragraphs to be displayed in the display order. Note that all paragraphs are separated with a line break and a space. Note also that you can use the line-break escape `\n` to break the line without leaving the paragraph.
* `scene` // Here you will write the name of the scene ASCII thumbnail. Ex: imgs/Example Scene.txt. You can use the [yaml data color code](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Data-Color-Codes) # Here you write Example Scene.
* `use actions` true | false // Here you will put `false` or `true` whether you want the dialog to use actions or not.
* actions:
  * `add attributes` // Here you will list all custom attributes that will be added the player if this dialog appears to him.
  * `give item` // Here you will list all items that will be given to the player. Note that if the player doesn't have enough inventory slots, the items will still be given.
  * health modification:
    * `diminution` // Here you will put an integer that will be removed from the player current health
    * `augmentation` // Here you will put an integer that will be added to the player current health
    * max health:
      * `diminution` // Here you will put an integer that will be removed from the player max health
      * `augmentation` // Here you will put an integer that will be added to the player max health
  * gold modification:
    * `diminution` // Here you will put an integer that will be removed from the player current gold
    * `augmentation` // Here you will put an integer that will be added to the player current gold
  * `remove item` // Here you will list all items that should be removed from the player inventory if the player has one or more in his inventory.
  * add to diary:
    * `known zones` // Here you will list all zones to be added to the player diary.
    * `known enemies` // Here you will list all enemies to be added to the player diary.
    * `known npcs` // Here you will list all npcs to be added to the player diary.
  * remove to diary:
    * `known zones` // Here you will list all zones to be removed from the player diary.
    * `known enemies` // Here you will list all enemies to be removed from the player diary.
    * `known npcs` // Here you will list all npcs to be removed from the player diary.
  * `use drink` // Here you will list all drinks the player will consume. It does the same action that when you buy a drink at an hostel or an npc.