<div align="center">
	<h1>i3quad</h1>
</div>

### _[ master/scr/i3quad](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/i3quad)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/i3quad)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#options)|
|  4  |[THE LAYOUT](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#the-layout)|
|  5  |[IN PROGRESS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#in-progress)|


# SYNOPSIS

```
i3quad [--fullscreen|-F|--focus|-f|--move|-m] <con>
i3quad --tile|-t
i3quad --help|-h
```

# OPTIONS

`--move|-m <con>`  
Move window to mark `_W<con>`

`--focus|-f <con>`  
Move window to mark `_W<con>`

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


