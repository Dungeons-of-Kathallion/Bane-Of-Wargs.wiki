## Introduction

Drinks are consumables that you can buy in hostels only. Once you buy them, you automatically consume them. Drinks can only affect the player health by restoring it my a defined amount. The specified amount can only go up to 999, when it is 999, it will set the player health to its maximum health.

Note that you can modify the price of an drink but depending on the hostel, it can change because of the cost value. The cost value is a modifier often between 0 and 2. As an example, if a drink/item/mount/anything cost 12 gold in its definition, in an hostel/blacksmith/forge/anything that have a cost value of 1.3, the price will be `12*1.3=15.6`. So keep that in mind.

An example of a drink definition:

```yaml
Purple Elixir:
  gold: 6.2
  healing level: 12
  description: "Purple Elixirs are expensive drinks but all great adventurers use them to get health back." 
```

Full explanation of all attributes:

* `gold` // this determine the base price in gold of the drink. Can vary following the hostel cost value.
* `healing level` // the number of hp that this drink restores when con consumed/bought. Can go up to 999, when this value is set to 999, it will set the player health to its maximum health.
* `description` // the description of the drink. It is never shown anywhere unless in the code. You do not have to write this attribute for the drink to work.