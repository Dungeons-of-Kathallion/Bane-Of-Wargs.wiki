## Introduction

An enemy category or list is a list of [enemy types](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Enemies) that is used in [map points](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Map-Points) to make enemies spawn.
Enemies categories are found in the [`lists.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/lists.yaml) file.
So, an enemy category definition has only 2 attributes: a name and a list of strings that are the enemies type.

An example of an enemy category definition:

```yaml
Flying Bosses:
- Kathallion Flying Terror
- Balrog
- Shire Flying Beast
```