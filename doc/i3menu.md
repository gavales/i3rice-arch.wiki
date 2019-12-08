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
[STDIN |] i3menu [--prompt|-p|-error|-e|--message|-s <text>]
       [--boxlayout|-b <p|e|l>]
       [--run|-r|--drun|-d]
       [--theme|-t <theme>]
       [--color|-c <color>]
       [--orientation|-o|--normal-win|-n]
       [--window|-W|--titlebar|-T|--fullscreen|-f|--mouse|-m]
       [--width|-w|--height|-H|--xoffset|-x|--yoffset|-y <integer>]
       [--location|-L|--lines|-l|--padding|-D|--columns|-C <integer>]
i3menu --help|-h
```

# OPTIONS

`--prompt|-p <text>`  
Prompt

`--message|-s <text>`  
Message to include, below prompt

`--error|-e <text>`  
Same as `--message` but turns menu red

`--run|-r`  
`rofi -show run` mode

`--drun|-d`  
`rofi -show drun` mode

`--color|-c <color>`  
Accent color. The name of one of in the variable
files in `~/.config/rofi`. This will only work
using the automatically created `_i3menu` theme

`--theme|-t <theme>`  
Specify `<theme>` to use

`--titlebar|-T`  
Spawn on focussed window title-bar  
Requires `TITLEBAR_HEIGHT` in `~/.config/rofi/.i3menuconfig`

`--mouse|-m`  
Spawn at mouse location

`--fullscreen|-F`  
Fullscreen mode

`--window|-W`  
Fill focussed window

`--normal-win|-n`  
Open menu as normal window

`--horizontal|-o`  
Make menu horizontal like `dmenu`

`--location|-L <integer>`  
Rofi location:  
```
1 2 3 northwest north  northeast
8 0 4 west      center east
7 6 5 southwest south  southeast
```

`--boxlayout|-b <p|e|l>`  
Elements of window to include: (p)rompt (e)ntry (l)istview

`--lines|-l <integer>`  
Number of vertical rows

`--columns|-C <integer>`  
No. of columns

`--xoffset|-x <integer>`  
Horizontal Offset

`--yoffset|-y <integer>`  
Vertical Offset

`--width|-w <integer>`  
Rofi width

`--height|-H <integer>`  
Rofi height, integer less than 100

`--padding|-D <text>`  
Padding

`--help|-h`  
Print this help

