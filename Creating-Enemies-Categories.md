# Introduction

An enemy category or list is a list of [enemy ids](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Enemies) that's used in [map points](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Points) to make enemies spawn.
Enemies categories are found in the [`lists.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/lists.yaml) file.
So, an enemy category definition has only 2 attributes: an id and a list of strings that are the enemies ids. Here's an hint: you can add more of an enemy type than another, so you can choose the enemy type percentage rate.

# Explanation

An example of an enemy category definition:

```yaml
Flying Bosses:
- Kathallion Flying Terror
- Balrog
- Shire Flying Beast
```

And the syntax:

```html
<enemy list id>:
- <enemy id(str)>
```