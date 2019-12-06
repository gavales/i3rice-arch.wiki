### _[ master/scr/i3menu](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/i3menu)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/i3menu)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/i3menu#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3menu#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3menu#options)|

__i3menu__ - Rofi wrapper script

# SYNOPSIS

```
[STDIN |] i3menu [--prompt|-p <text>]
       [--run|-r|--drun|-d]
       [--color|-c <color>]
       [--window|-W|--titlebar|-T|--fullscreen|-f|--mouse|-m]
       [--orientation|-o <vertical|horizontal>]
       [--width|-w|--height|-H|--xoffset|-x|--yoffset|-y <integer>]
       [--location|-L|--lines|-l|--padding|-P <integer>]
i3menu --help|-h
```

# OPTIONS

`--prompt|-p <text>`  
Prompt

`--orientation|-o [vertical|horizontal]`  
Vertical or horizontal (like dmenu)

`--run|-r`  
`rofi -show run` mode

`--drun|-d`  
`rofi -show drun` mode

`--titlebar|-T`  
Spawn on focussed window title-bar  
Requires `TITLEBAR_HEIGHT` in `~/.config/rofi/.i3menuconfig`

`--mouse|-m`  
Spawn at mouse location

`--fullscreen|-f`  
Fullscreen mode (in progress)

`--window|-W`  
Fill focussed window

`--color|-c <color>`  
Accent color. The name of one of in the variable files in .config/rofi

`--location|-L <integer>`  
Rofi location:  
```
1 2 3
8 0 4
7 6 5
```

`--lines|-l <integer>`  
Number of vertical rows

`--xoffset|-x <integer>`  
Horizontal Offset

`--yoffset|-y <integer>`  
Vertical Offset

`--width|-w <integer>`  
Rofi width

`--height|-H <integer>`  
Rofi height, integer less than 100

`--padding|-P <text>`  
Padding

`--help|-h`  
Print this help

