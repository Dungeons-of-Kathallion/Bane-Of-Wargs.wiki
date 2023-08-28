## Introduction

Map points are specific map locations store in the [`map.yaml`](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/blob/master/data/map.yaml) file that are displayed as two coordinates: `x` and `y`. Where x is the east/west axes and y the south/north axes. Map points required 4 attributes to work, but there are other that are optional.

A generic map point:

![Snap(4)](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/assets/87318892/7e9d6bc6-aff8-4d05-afd5-84e4800bb562)

Map points should be named `point<number>` otherwise, it will not work, where number is an integer. All points in the `map.yaml` file should be store by numerical order (starting from 0 to any number). Two map points shouldn't be named the same.

```
        y+1
         N           x: 1 // means it is 1 time to the east
         ^
        / \          x: -1 // means it is 1 time to the west
x-1 W <     > E x+1
        \ /          y: 1 // means it is 1 time to the north
         v          
         S           y: -1 // means it is 1 time to the south
        y-1         
```