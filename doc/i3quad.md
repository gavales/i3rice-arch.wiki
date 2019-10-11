### _[ master/scr/i3quad](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/i3quad)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/i3quad)_
|     | Table of Contents |
|:---:|:--- |

|  1  |[The Layout](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#the-layout)|
The-Layout

```
			┌┈┈┈┈┈┈┈┈┬┈┈┈┈┈┐
			│  _W4   │ _W1 │▒
			├┈┈┈┈┈┈┈┈┼┈┈┈┈┈┤▒
			│  _W3   │ _W2 │▒
			│        │     │▒
			└┈┈┈┈┈┈┈┈┴┈┈┈┈┈┘▒
			  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
```

|  2  |[Usage](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#usage)|
Usage

```
i3quad [--move|-m] <con>
i3quad [--fullscreen|-f]
i3quad [--tile|-t]
i3quad --help|-h
```

|  3  |[Options](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#options)|
Options

+ `--move|-m <con>`
	+ Move window to mark `_W<con>`

+ `--fullscreen|-f <con>`
	+ Toggle mark `_W<con>` fullscreen

+ `--tile|-t`
	+ Tile currently focussed window

+ `--help|-h`
	+ Print this help

|  4  |[In progress](https://github.com/StillANixRookie/i3rice-arch/wiki/i3quad#in-progress)|
In-progress

+ `--focus-last|-l`
	+ Focus last focussed window moving launched window to <con>


# i3quad
- my i3 layout launcher, inspired by budlabs' i3fyra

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

## Usage

```
i3quad [--move|-m] <con>
i3quad [--fullscreen|-f]
i3quad [--tile|-t]
i3quad --help|-h
```

## Options

+ `--move|-m <con>`
	+ Move window to mark `_W<con>`

+ `--fullscreen|-f <con>`
	+ Toggle mark `_W<con>` fullscreen

+ `--tile|-t`
	+ Tile currently focussed window

+ `--help|-h`
	+ Print this help

## In progress

+ `--focus-last|-l`
	+ Focus last focussed window moving launched window to <con>


