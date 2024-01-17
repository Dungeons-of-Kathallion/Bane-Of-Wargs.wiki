## Introduction

Drinks are consumables that you can buy in hostels only. Once you buy them, you automatically consume them. Drinks can only affect the player health by restoring it my a defined amount. The specified amount can only go up to 999, when it is 999, it will set the player health to its maximum health.

Not that the price of drinks can vary depending on the [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value) attribute from where you bought it.

## Explanation

An example of a drink definition:

```yaml
Purple Elixir:
  gold: 6.2
  healing level: 12
  description: "Purple Elixirs are expensive drinks but all great adventurers use them to get health back." 
```

Full explanation of all attributes:

* `gold` // this determine the base price in gold of the drink. Can vary following the hostel/NPC [cost value](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Cost-Value).
* `healing level` // the number of hp that this drink restores when con consumed/bought. Can go up to 999, when this value is set to 999, it will set the player health to its maximum health.
* `description` // the description of the drink. It is never shown anywhere unless in the code. You do not have to write this attribute for the drink to work.