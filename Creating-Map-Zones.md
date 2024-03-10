# Introduction

Map zones are sort of places, a thing that regroups different [map points](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Points) into a single 'zone'. They can be viewed as a structure (like a village, a forge, an hostel, a castle...) or a specific 'biome'. Map zones are used to differentiate different map points from others, creating regions in the map. There're many types of map zones; a few one who're interactive and all the others who're just here to make diversity. In this wiki page you'll learn about every type of map zone, their specificity and how you define them in the [`zone.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/zone.yaml) data file, which is the file where map zones are located and defined.

_Note that it's recommended to check the [Map Zones Representatives Characters](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Map-Zones-Representatives-Characters) wiki page for additional knowledge._

# Explanation

The only zone types who change of yaml keys, are the interactive ones such as villages, hostels, forges, blacksmiths, churches and finally castles. Every other zone types (that you'll find at the [Map Zones Representatives Characters](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Map-Zones-Representatives-Characters) wiki page) defines the same. Here's a little index where you'll easily access to every zone type definition:

- [Generic Zones](#generic-zones)
- [Villages](#villages)
- [Hostels](#hostels)
- [Forges](#forges)
- [Blacksmiths](#blacksmiths)
- [Churches](#churches)
- [Castles](#castles)

## Generic Zones

```html
<zone id>:
  name: <zone displayed name(str)>
  description: <zone description(str)>
  type: <zone type(str)>
  map:
    map full: |  # the vanilla template but you can use anyone you'd like
      x__________x
      |          |
      |          |
      |          |
      |          |
      x__________x
    map raw: |  # the vanilla template but you can use anyone you'd like
      x__________x  # the map raw key isn't required, it's just to keep
      |          |  # a clear map without the yaml data color codes
      |          |  # that're in the map full key
      |          |
      |          |
      x__________x
```

* `name` // here you'll enter the display name of the map zone.
* `description` // here you'll enter a clear and concise description of the map zone that'll be displayed in the [player's diary](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide#d-diary).
* `type` // here you'll enter the map zone type. Find every possible types at the [Map Zones Representatives Characters](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Map-Zones-Representatives-Characters) wiki page.
* map
  * `map full` // here you'll enter a multi-string that is the map zone representative ASCII art-image. This can contain [yaml data color codes](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Data-Color-Codes).
  * `map raw` // this field is used in the vanilla game data to stores the map ASCII art without the [yaml data color codes](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Data-Color-Codes). This field isn't required.

## Villages

```html
<zone id>:
  name: <zone displayed name(str)>
  description: <zone description(str)>
  type: "village"
  map:
    map full: |  # the vanilla template but you can use anyone you'd like
      x__________x
      |          |
      |          |
      |          |
      |          |
      x__________x
    map raw: |  # the vanilla template but you can use anyone you'd like
      x__________x  # the map raw key isn't required, it's just to keep
      |          |  # a clear map without the yaml data color codes
      |          |  # that're in the map full key
      |          |
      |          |
      x__________x
  news: <texts(list)>
  content:
    hostels: <map zones id(list)>  # put "- None" for none
    blacksmiths: <map zones id(list)>  # put "- None" for none
    forges: <map zones id(list)>  # put "- None" for none
    stables: <map zones id(list)>  # put "- None" for none
    churches: <map zones id(list)>  # put "- None" for none
```

* `name` // here you'll enter the display name of the map zone.
* `description` // here you'll enter a clear and concise description of the map zone that'll be displayed in the [player's diary](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Gameplay-Guide#d-diary).
* `type` // here you'll enter the map zone type: village.
* map
  * `map full` // here you'll enter a multi-string that is the map zone representative ASCII art-image. This can contain [yaml data color codes](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Data-Color-Codes).
  * `map raw` // this field is used in the vanilla game data to stores the map ASCII art without the [yaml data color codes](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Data-Color-Codes). This field isn't required.
* `news` // a list of strings that gets displayed in the UI, as news.
* content
  * `hostels` // the list of map zones that are hostels, that're in the village.
  * `blacksmiths` // the list of map zones that are blacksmiths, that're in the village.
  * `forges` // the list of map zones that are forges, that're in the village.
  * `stables` // the list of map zones that are stables, that're in the village.
  * `churches` // the list of map zones that are churches, that're in the village.
