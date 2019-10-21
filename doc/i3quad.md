<div align="center">
	<h1>i3quad</h1>
</div>

### _[ master/scr/i3quad](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/i3quad)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/i3quad)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[i3quad](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#i3quad)|
# i3quad
- my i3 layout launcher, inspired by budlabs' i3fyra

## Synopsis

```
i3quad [--focus|-f|--move|-m] <con>
i3quad [--fullscreen|-F]
i3quad [--tile|-t]
i3quad [--help|-h]
```

## Options

+ `--move|-m <con>`
	+ Move window to mark `_W<con>`

+ `--focus|-f <con>`
	+ Move window to mark `_W<con>`

+ `--fullscreen|-F <con>`
	+ Toggle mark `_W<con>` fullscreen

+ `--tile|-t`
	+ Tile currently focussed window

+ `--help|-h`
	+ Print this help

## The Layout

```
			┌┈┈┈┈┈┈┈┈┬┈┈┈┈┈┐
			│  _W4   │ _W1 │▒
			├┈┈┈┈┈┈┈┈┼┈┈┈┈┈┤▒
			│  _W3   │ _W2 │▒
			│        │     │▒
			└┈┈┈┈┈┈┈┈┴┈┈┈┈┈┘▒
			  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
```

## In progress

+ `--focus-last|-l`
	+ Focus last focussed window moving launched window to <con>


