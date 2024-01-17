## Introduction
What is called a 'Cost Value' is a floating number, which will be used to modify the cost of an [item](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki) for example, in order to make buying stuff more interesting and it makes items more valuable depending on the place of the map.

## Explanation
Here, we'll take this item as an example:
```yaml
Old Rusted Dagger:
  display name: "Old Rusted Dagger"
  upgrade tier: 0
  type: "Weapon"
  damage: 3
  defend: 2
  agility: .09
  gold: 3.56
  critical hit chance: .06
  description: "An old rusted dagger."
```

As you can see, this item has a value of `3.56 gold`. As said sooner, the goal of a cost value is to modify an item, drink etc... gold value. We could display that as a math function:
```math
f(gold; cost-value) = gold * cost-value 
```
If we choose to apply a cost value of for example `1.3` to the item gold:
```math
f(3.56; 1.3) = 3.56 * 1.3
             = 4.628
             = 4.63
```
Note that the game always round gold values to 2 digits after the period. Also note that the cost value apply to both buy and sell gold.

## Where Is It Used

Cost values can be defined in [map zones](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Zones) or [NPCS](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-NPCS), anywhere you can buy/sold stuff. The cost value will be applied to items, drinks and mounts.