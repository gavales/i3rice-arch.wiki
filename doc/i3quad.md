### _[ master/scr/i3quad](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/i3quad)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/i3quad)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#options)|
|  4  |[THE LAYOUT](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#the-layout)|
|  5  |[IN PROGRESS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#in-progress)|

__i3quad__ - my i3 layout launcher, inspired by budlabs' `i3fyra`

# SYNOPSIS

```
i3quad [--fullscreen|-F|--focus|-f|--move|-m] <con>
i3quad --resize|-r '<con> +|-|%|<integer|*> +|-|%|<integer|*>'
i3quad --tile|-t
i3quad --help|-h
```

# OPTIONS

`--move|-m <con>`  
Move window to mark `_W<con>`

`--focus|-f <con>`  
Move window to mark `_W<con>`

`--resize|-r '<con> +|-|%|<integer|*> +|-|%|<integer|*>'`  
Resize/set container `_W<con>`'s dimensions. First argument
is the target container, second is the width increment/value,
third is the height increment/value. Eg.

+ `i3quad -r '1 +20 -40'`  
Increases width of container 1 by 20 px or 20 ppt.  
Decreases height of container 1 by 40 px or 40 ppt.
+ `i3quad -r '2 %20 +40'`  
Sets width of container 2 to 20% of screen.  
increases height of container 2 by 40 px or 40 ppt.
+ `i3quad -r '3 20 40'`  
Sets width of container 3 to 20 pixels.  
Sets height of container 3 to 20 pixels.
+ `i3quad -r '4 * -40'`  
Doesn't change width of container 4.  
Decreases height of container 4 by 40 px or 40 ppt.

`--fullscreen|-F <con>`  
Toggle mark `_W<con>` fullscreen

`--tile|-t`  
Tile currently focussed window

`--help|-h`  
Print this help

# THE LAYOUT

```
			┌┈┈┈┈┈┈┈┈┬┈┈┈┈┈┐
			│  _W4   │ _W1 │▒
			├┈┈┈┈┈┈┈┈┼┈┈┈┈┈┤▒
			│  _W3   │ _W2 │▒
			│        │     │▒
			└┈┈┈┈┈┈┈┈┴┈┈┈┈┈┘▒
			  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
```

# IN PROGRESS

`--focus-last|-l`  
Focus last focussed window moving launched window to <con>


