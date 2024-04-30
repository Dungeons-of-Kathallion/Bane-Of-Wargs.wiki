# Table Of Content

* [Introduction](#introduction)
* [Crating Your First Script](#creating-your-first-script)
* [Game Re-Usable Variables](#game-re-usable-variables)
* [Game Engine Classes And Functions](#game-engine-classes-and-functions)

## Introduction

_As this guide is advanced, it's recommended to check every other wiki pages before this one._

Bane Of Wargs can be easily modded and there is quite a lot of possibilities. But custom scripts allows the game engine to be even more modular, allowing plugins to have no limits of what's possible to do. Custom scripts let you interact with the game engine, how the regular game data won't allow you. Custom scripts are python scripts, as the game engine is coded in python, that allow you to interact with the game engine by importing the game engine's many class and functions, and by importing [major game variables](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Game-Re%E2%80%90Usable-Variables). Currently, there is two ways to get a custom script triggered: in [dialogs](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Writing-Dialogs) and [events](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Events) and when using [utility items](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#utilities). This guide contains every bit of information about custom scripting, going from the explanation of every class of the game engine, and how to create custom scripts properly. You can find many examples of game custom scripts [here](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/scripts/)._Note that you wanna have a basic understanding of python to create custom scripts._

# Creating Your First Script

Custom scripts are placed under the [`scripts/`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/tree/master/scripts) directory, in the root. You can name your script pretty much however you want. Once you create it, you wanna create a basic function, that you then run at the very last line of your script:

```python
def run():
    print("Hello !")

# Run the action
run()
```

This simple script will print `Hello !` to the UI. Note that the game engine doesn't use print functions, and it has its own print function, that has some functionalities and improvements, as printing faster and formatting numbers (_same for the input function_):

```python
from terminal_handling import cout, cinput  # import game engine console functions

def run():
    cout("Hello !")
    cinput("How are you?")

# Run the action
run()
```

The script will now print `Hello !` to the console, and ask how the player is. We can upgrade the script by making a choice menu, and make the script respond differently, following the choice:

```python
import terminal_handling  # import the terminal_handling class
from terminal_handling import cout  # import game engine console functions

def run():
    cout("Hello !")
    cout("How are you?")
    choice = terminal_handling.show_menu(['Doing great!', 'Amazing!', 'Fine'])  # display a choice menu with a list of choices, and store the choice to a `choice` variable
    
    if choice == 'Doing great!' or choice == 'Amazing!':
      cout("Perfect!")
    else:
      cout("Cool.")

# Run the action
run()
```

The script is now more complex, but it has noting to do with the game. To introduce the [game re-usable variables](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Game-Re%E2%80%90Usable-Variables), we're gonna store that response to a player attribute we're gonna create:

```python
import terminal_handling  # import the terminal_handling class
from terminal_handling import cout  # import game engine console functions

def run(player):
    cout("Hello !")
    cout("How are you?")
    choice = terminal_handling.show_menu(['Doing great!', 'Amazing!', 'Fine'])  # display a choice menu with a list of choices, and store the choice to a `choice` variable
    player["mood"] = choice  # store the choice to a new player attribute
    
    if choice == 'Doing great!' or choice == 'Amazing!':
      cout("Perfect!")
    else:
      cout("Cool.")

# Run the action
run(player)  # import the `player` game variable, which contains the player save data
```

Our script now also stores that answer to a new player attribute we called `mood`. But let's rewrite the script from scratch, and make a script that randomly choose an enemy thumbnail, and ask the player which enemy it is, which multiple choices (taken from [`scripts/drawing_enigma.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/scripts/drawing_enigma.py):

```python
import random
import time
import text_handling  # import the game engine's class that formats text
import terminal_handling  # import the game engine's class that handles console stuff
from colors import *  # import the game engine's class that contains a database of terminal compatible color
from terminal_handling import cout, cinput  # import console output and input functions

def run(enemy, player, preferences):
    completed = False  # let know that the player hasn't completed the enigma

    chosen_enemy = ""  # placeholder
    while chosen_enemy not in player["enemies list"]:  # as long is the chosen enemy is not known by the player, choose another one from the game variable 'enemy', which contains every enemy data.
        chosen_enemy = list(enemy)[
            random.randint(0, len(list(enemy))) - 1  # choose a random enemy
        ]
    chosen_enemy_data = enemy[chosen_enemy]  # load the enemy data

    options = [chosen_enemy]  # create the list that contains all the possible choices, by already adding the right enemy
    count = 0
    while count < 4:  # choose four more random enemies, to add to the possible choices
        random_enemy = list(enemy)[random.randint(0, len(list(enemy)) - 1)]
        if random_enemy not in options:  # check if the chosen enemy isn't already in the choices
            options += [random_enemy]
            count += 1
    random.shuffle(options)  # randomize the list, so that the choices are shuffled

    while not completed:  # loop while the player hasn't complete the enigma
        text_handling.clear_prompt()  # clear the terminal screen
        text_handling.print_enemy_thumbnail(chosen_enemy, preferences)  # use the text_handling game engine's class to print the enemy thumbnail just from its name.
        cout(f"\n{COLOR_STYLE_BRIGHT}Which enemy is this?{COLOR_RESET_ALL}")  # just prompt text

        choice = terminal_handling.show_menu(options)  # display the menu with the possible choices
        if choice == chosen_enemy:  # if the player's right
            cout(f"\n{COLOR_CYAN}Right answer!{COLOR_RESET_ALL}")
            completed = True  # mark the enigma as completed and close the loop
            return completed
        else:
            cout(f"\n{COLOR_YELLOW}Wrong answer!{COLOR_RESET_ALL}")  # inform the player he's wrong
            time.sleep(2)


# Actually run the action, and tells the game which arguments to use
run(enemy, player, preferences)
```

This is a good example of how re-usable variables can be used, as databases. Now, to actually make these scripts run, we're gonna create a simple [utility item](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#utilities):

```yaml
Custom Script Runner:
  type: "Utility"
  key: 'J'
  script name: example_script.py
  gold: 99
  arguments:  # as the script requires these three
  - enemy
  - player
  - preferences
  description: our custom script runner!
  thumbnail: placeholder string
```

If we load the game, and we add ourselves the item using the debug command `$player$data$` we'll be able to run the script:

---

![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/a44eb38c-c050-4aba-a636-af0889001fad)
![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/bac95aac-9842-4bfb-94ae-d1a4b2100fb7)
![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/8bcb0d82-988b-4808-b4f7-7fcbd7ca6036)
![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/e04f9230-4d87-47e9-8627-33d8dcf62509)

Check the [Wiring Dialogs](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Writing-Dialogs) wiki page to know how to run scripts from dialogs, and the [Creating Events](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Events) wiki page to know how to run scrips from events.

# Game Re-Usable Variables

Now, a little bit more about game variables. Game variables are dictionaries, that for the most part contain the game content data, as enemies, npcs, map points, map zones, etc... and other the player save data, the preferences etc... You'll often use these variables when creating variables, and you always have to list them in an `arguments` key, at the same location as the `script name` key (_you don't need an `arguments` key if your script doesn't require any_). [This page](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Game-Re%E2%80%90Usable-Variables) contains the list of every game variable, and its content. What I recommend you to do is to make a string that just prints to the console the content of every game variable, so you have more knowledge on how they are.

Starting from [v0.24-alpha](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/releases/tag/0.24-alpha), 'custom-made' arguments can be specified like this:

```yaml
arguments:
- player  # a regular argument
- zone
- custom_one_2: True     # a custom made one
- custom_one_3: "hello"  # it can really be anything
- custom_one_4: 8
- custom_one_5: [1, 7, 8]  # it can be a simplified list
- custom_one_6:            # or a regular list
  - 1
  - 7
  - 8
- custom_one_7: {"first key": "hi", "second key": "hi again"}  # or a simplified dictionary
- custom_one_8:                                                # or a regular one
  first key: "hi"
  second key: "hi again"
```

# Game Engine Classes And Functions

This final part of the guide will be the most important part, as every class and their functions will be explained here, so that you know the main ones, and you're able to create custom scripts that interact with the game engine, and that uses useful functions.

* [battle.py](#battlepy)
* [check_yaml.py](#check_yamlpy)
* [consumable_handling.py](#consumable_handlingpy)
* [data_handling.py](#data_handlingpy)
* [dialog_handling.py](#dialog_handlingpy)
* [dungeon.py](#dungeonpy)
* [enemy_handling.py](#enemy_handlingpy)
* [event_handling.py](#event_handlingpy)

## battle.py

The [`battle.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/battle.py) class handles all of the game combat UI. Here are all of its functions (_Note that you should use the [enemy_handling.py](#enemy_handlingpy) class to make enemy spawn instead of battle.py_):

| Name                    | Arguments                                                                                                                                                                                                                                                                                                                                                                     | Description                                                                                            |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| calculate_player_risk() | `player`, `item`, `enemies_remaining`, `chosen_enemy`, `enemy`, `player_damage_coefficient`, `enemies_damage_coefficient`                                                                                                                                                                                                                                                     | Simulate a fight with `enemies_remaining` `enemy` enemies, to return the risk percentage of the player |
| encounter_text_show()   | `player`, `item`, `enemy`, `map`, `map_location`, `enemies_remaining`, `lists`, `defeat_percentage`, `preferences`, `drinks`, `npcs`, `zone`, `mounts`, `mission`, `start_player`, `dialog`, `text_replacements_generic`, `player_damage_coefficient`, `previous_player`, `save_file`, `start_time`, `enemies_damage_coefficient`, `entry_data`, `enemies`, `no_run_away`=False | Display the encountering text of enemy pool list `entry_data`                                          |
| fight()                 | `player`, `item`, `enemy`, `map`, `map_location`, `enemies_remaining`, `lists`, `preferences`, `drinks`, `npcs`, `start_player`, `zone`, `dialog`, `mission`, `mounts`, `player_damage_coefficient`, `start_time`, `text_replacements_generic`,  `previous_player`, `save_file`, `enemies_damage_coefficient`, `defeat_percentage`, `entry_data`, `enemies`                   | Start fight of enemy pool list `entry_data`                                                            |

## check_yaml.py

The [`check_yaml.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/check_yaml.py) class won't be a class you'll use for custom scripting, as it contains the functions to run tests on the loaded game data. But if you're interested in contributing, you might want to check yourself the class and analyze it.

## colors.py

The [`colors.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/colors.py) class is a database of color codes, used for colored terminal input. Just check the class if you need a color code you're searching for.

## consumable_handling.py

The [`consumable_handling.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/consumable_handling.py) class contains a set of function that generates the effect of consumables, or print its effects to the console. There are many small functions, so we're only gonna go over the three main ones you have a chance to ever use:

| Name                       | Arguments                                                                                                                                                                                                                                                                                                               | Description                                                                                                                                                                          |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| consume_consumable()       | `item_data`, `consumable_name`, `player`, `dialog`, `preferences`, `text_replacements_generic`, `lists`, `map_location`, `enemy`, `item`, `drinks`, `start_player`, `npcs`, `zone`, `mounts`, `mission`, `player_damage_coefficient`, `previous_player`, `save_file`, `map`, `start_time`, `enemies_damage_coefficient` | Consume consumable `consumable_name`                                                                                                                                                 |
| print_consumable_effects() | `current_effect_type`, `current_effect_data`                                                                                                                                                                                                                                                                            | Output to the console the visible effects of effect `current_effect_data` of type `current_effect_type` (display percentages instead of meaning numbers of print_consumable_effects) |
| print_active_effect_info() | `effect_data`, `player`                                                                                                                                                                                                                                                                                                 | Print the effects of a visible effect `effect_data`, on the `player` (display meaning numbers instead of percentages of print_consumable_effects)                                    |

## data_handling.py

The [`data_handling.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/data_handling.py) class contains functions to load the game data, and to download stuff from online locations, using [fsspec](https://pypi.org/project/fsspec/). Here are all the functions:

| Name                          | Arguments                                                                              | Description                                                                                                                                                                                                                                                                               |
|-------------------------------|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| load_game_data()              | `which_type`, `preferences`                                                            | Determine which game data to load and from where, and load it (and analyze it if the preferences 'analyze' option is set to enabled). Return every game data variables: `map`, `item`, `drinks`, `enemy`, `npcs`, `start_player`, `lists`, `zone`, `dialog`, `mission`, `mounts`, `event` |
| update_game_data()            | `preferences`, `latest_game_data_version`                                              | Redownload the game vanilla data at '{bow-folder}/game/', from latest game data version                                                                                                                                                                                                   |
| fsspec_download()             | `github_file`, `destination_point`, `download_branch`, `download_repo`, `download_org` | Download a file from path `github_file` to destination path `destination_point`, from github account `donload_org`, repo `download_repo`, and branch/tag `download_branch`                                                                                                                |
| temporary_git_file_download() | `selected_file`, `url`                                                                 | Download a file from path `selected_file` from github url `url`, in a created temporary folder, and return the data of the file in a string                                                                                                                                               |
| open_file()                   | `file_path`                                                                            | Open file from path `file_path` with default user terminal editor                                                                                                                                                                                                                         |

## dialog_handling.py

The [`dialog_handling.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/dialog_handling.py) class contains function to load dialog and their conversations. The only function you need to know about is the one to trigger a dialog:

| Name           | Arguments                                                                                                                                                                                                                           | Description                                                                                                                             |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| print_dialog() | `current_dialog`, `dialog`, `preferences`, `text_replacements_generic`, `player`, `drinks`, `item`, `enemy`, `npcs`, `start_player`, `lists`, `zone`, `mission`, `mounts`, `start_time`, `map`, `save_file`, `player_damage_coefficient`, `enemies_damage_coefficient`, `previous_player`, `mission_offered`=None | Triggers dialog `current_dialog`. Specify a mission id at `mission_offered` if you want conversation actions like 'accept()' to be ran |

## dungeon.py

The [`dungeon.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/dungeon.py) class handles the dungeon UI. It only contains one function, that starts the dungeon loop:

| Name           | Arguments                                                                                                                                                                                                                                                                                                              | Description                                         |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| dungeon_loop() | `player`, `current_dungeon`, `lists`, `enemy`, `start_player`, `item`, `start_time`, `preferences`, `npcs`, `drinks`, `zone`, `mounts`, `dialog`, `mission`, `map_location`, `text_replacements_generic`, `player_damage_coefficient`, `enemies_damage_coefficient`, `previous_player`, `save_file`, `map` | Starts dungeon loop of dungeon id `current_dungeon` |

## enemy_handling.py

The [`enemy_handling.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/enemy_handling.py) class handles enemy spawning actions:

| Name                         | Arguments                                                                                                                                                                                                                                                                                                                    | Description                                                              |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| generate_enemies_from_list() | `lists`, `list_enemies`, `player`                                                                                                                                                                                                                                                                                            | Randomly generate a list of enemies, with enemy pool list `list_enemies` |
| spawn_enemy()                | `map_location`, `list_enemies`, `enemy`, `item`, `lists`, `start_player`, `map`, `player`, `preferences`, `drinks`, `npcs`, `zone`, `mounts`, `mission`, `dialog`, `player_damage_coefficient`, `text_replacements_generic`, `start_time`, `previous_player`, `save_file`, `enemies_damage_coefficient`, `no_run_away`=False | Summon enemy pool list `list_enemies`                                    |

## event_handling.py

The [`event_handling.py`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/source/event_handling.py) class handles events:

| Name                      | Arguments                                                                                                                                                                                                                                                                                                    | Description                                                                                                        |
|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| event_triggering_checks() | `event_id`, `event`, `player`, `map`, `zone`                                                                                                                                                                                                                                                                 | Return a boolean value that tells if the event id `event_id` can be triggered at the current player circumstances  |
| trigger_event()           | `event_id`, `event`, `player`, `mission`, `dialog`, `preferences`, `text_replacements_generic`, `drinks`, `item`, `enemy`, `npcs`, `start_player`, `lists`, `zone`, `mounts`, `start_time`, `map`, `save_file`, `map_location`, `player_damage_coefficient`, `previous_player`, `enemies_damage_coefficient` | Trigger event id `event_id` triggers                                                                               |