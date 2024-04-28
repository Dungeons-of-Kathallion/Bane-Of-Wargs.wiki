# Introduction

[Map Items](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#maps) are items that're part of the 'map' item type. These items are used by the player to get information about a specific place. Every map item has a file in the [`/imgs`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/tree/master/imgs) directory, which has the ASCII art of the map content in it. You can't use [yaml data color codes](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Yaml-Data-Color-Codes) in this file, unlike every others. The game engine create colors when displaying itself, so you don't have to do it. In this wiki page, you'll learn everything about how the game engine display map items, so you'll able to create your own map item properly. Note that as any artwork, you need to copyright it in the plugin's copyright file.

# Explanation

First, you'll need to create your own ASCII art that represents the place you want this map to display, and that can be a challenge. You can checkout [this website](https://www.toptal.com/designers/htmlarrows/letters/), where you'll you find pretty much every ASCII character you'll need for that map. Note that that the ASCII art should be 53 characters in length. You can fin interesting ASCII art characters at [this wiki page](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Map-Zones-Representatives-Characters). 

<details>

<summary>Some tips</summary>

Here's some useful tips when making a map ASCII art:

First, make a small representation with basic characters of the place you want to represent (shot taken from a [Bane-Of-Wargs Map Editor environment](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs-Map-Editor):

![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/37b7be23-01fd-4a9b-bb3f-80a5fc341030)

I want to represent the Forlindon Woods, which's the lime green cells. It looks like this in ASCII art, pretty much:

```
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈PP≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈PPPPPPP≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPPPPP≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈PPPPPPPPPPPPPPPPPPPPPPPPPP≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPPPPPPPPP≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPPPPPPPPPPPP≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPPPPPPPPPPPXXXXXXXXX≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPPPPPPPPPPPXXXXXXXXXXXXXXX≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPPPPPPPXXXXXXXXXXXXXXXXXXX≈
≈≈≈≈≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPPPPPPPXXXXXXXXXXXXXXXXXXX≈
≈≈≈≈≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPP≈≈≈≈XXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈PPPPPPPPPPPPPPPPP≈≈XXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
```

The Forlindon Woods are represented by `P` characters, the outer lands, a `X` and the sea a `≈` character. Now, we add some special characters to the main land:

```
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟⌂⌂⌂↟↟≡≡≡≡≡≡≡≡↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≡≡≡↟≡≡↟↟↟↟↟↟↟↟↟↟↟↟↟↟≡≡≡↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡↟↟↟↟↟↟↟⌂⌂⌂⌂↟⤊⤊↟↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡≡↟↟↟↟↟⟰⟰↟⌂⌂⌂⌂↟↟↟↟↟↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡↟↟↟↟↟↟↟↟⌂⌂⌂↟↟↟⟰⟰↟↟↟↟↟↟↟↟↟XXXXXXXXX≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡↟↟↟↟↟↟↟↟↟⟰⤊↟⌂⌂↟↟↟↟↟↟↟↟↟↟XXXXXXXXXXXXXXX≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟XXXXXXXXXXXXXXXXXXX≈
≈≈≈≈≈≈≈≈≈≈≈≡↟↟⤊↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟XXXXXXXXXXXXXXXXXXX≈
≈≈≈≈≈≈≈≈≈≈≈≡≡↟⤊⤊↟↟≡≡≡↟↟≡↟↟↟↟≈≈≈≈XXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≡≡≡≡≡≡≡≡≡≡≡≡≡↟↟↟↟≈≈XXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈XXXXXXXXXXXXXXXXXXXXXXXXX
```

If the characters seems shifted, it's just that your font isn't a monospace one. Now some details to the outer lands:

```
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟⌂⌂⌂↟↟≡≡≡≡≡≡≡≡↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≡≡≡↟≡≡↟↟↟↟↟↟↟↟↟↟↟↟↟↟≡≡≡↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡↟↟↟↟↟↟↟⌂⌂⌂⌂↟⤊⤊↟↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡≡↟↟↟↟↟⟰⟰↟⌂⌂⌂⌂↟↟↟↟↟↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡↟↟↟↟↟↟↟↟⌂⌂⌂↟↟↟⟰⟰↟↟↟↟↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡↟↟↟↟↟↟↟↟↟⟰⤊↟⌂⌂↟↟↟↟↟↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞≈
≈≈≈≈≈≈≈≈≈≈≈≡↟↟⤊↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞≈
≈≈≈≈≈≈≈≈≈≈≈≡≡↟⤊⤊↟↟≡≡≡↟↟≡↟↟↟↟≈≈≈≈⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≡≡≡≡≡≡≡≡≡≡≡≡≡↟↟↟↟≈≈⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≡⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈⌂≡⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈⌂≡⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≡⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈⌂≡⇞⇞⌂⌂⌂⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≡⇞⇞⇞⇞⌂⌂⌂⌂⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
```

Then I've realize that maybe I'll need to cut the bottom a bit. After that, we add some cool details to the sea. And here's the final result:

```
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈¬≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟↟↟↟≈≈≈¬≈≈≈≈≈≈≈≈≈≈≈≈<>≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟⌂⌂⌂↟↟≡≡≡≡≡≡≡≡↟↟↟≈≈≈≈≈\/\/\≈≈≈≈≈≈≈≈
≈≈≈≈≈≡≡≡↟≡≡↟↟↟↟↟↟↟↟↟↟↟↟↟↟≡≡≡↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡↟↟↟↟↟↟↟⌂⌂⌂⌂↟⤊⤊↟↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈¬≈≈≈
≈≈≈≈≈≈≈≡≡≡↟↟↟↟↟⟰⟰ayar⌂↟↟↟↟↟↟↟↟↟↟↟↟≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
≈¬≈≈≈≈≈≡↟↟↟↟↟↟↟↟⌂town↟⟰⟰↟↟↟↟↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞≈≈≈≈≈≈≈≈≈≈≈
≈≈≈≈≈≈≈≡≡↟↟↟↟↟↟↟↟↟⟰⤊↟⌂⌂↟↟↟↟↟↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞≈≈≈≈≈
≈≈≈≈≈≈≈≈≈≈≈↟↟↟↟↟↟↟FORLINDON↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞≈≈
≈{«≈≈≈≈≈≈≈≈≡↟↟⤊↟↟↟↟↟WOODS↟↟↟↟↟↟↟↟⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞≈
≈≈««>≈≈≈≈≈≈≡≡↟⤊⤊↟↟≡≡≡↟↟≡↟↟↟↟≈≈≈≈⇞⇞⇞⇞⇞⇞CALIFORN⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈≈≈≡≡≡≡≡≡≡≡≡≡≡≡≡↟↟↟↟≈≈⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞WOODS⇞⇞⇞⇞⇞⇞⇞⇞
≈≈≈≈≈≈≈≈≈¬≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞⇞
```

And here's how it looks in-game:

![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/69cb9a6e-57bc-404e-9424-09f0ae850222)

![image](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/2f9fab9d-c821-45c9-8732-ebb04c98ed65)

</details>

To enhance the map ASCII art, the game engine add colors to add, like real maps: every `≈` characters, who're supposed to be oceans or lakes, will be printed with the `\033[38;2;250;223;199m` ANSI escape code. Human civilizations characters `⌂`,`⟰`,`⤊`,`±` and `⇭` are printed with the `\033[38;2;255;195;141m` ANSI escape code. Every other characters are printed with the `\033[38;2;255;208;166m` ANSI escape code.