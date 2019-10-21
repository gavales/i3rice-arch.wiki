<div align="center">
	<h1>i3lch</h1>
</div>

### _[ master/scr/i3lch](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/i3lch)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/i3lch)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[Synopsis](https://github.com/StillANixRookie/i3rice-arch/wiki/i3lch#synopsis)|
|  2  |[Options](https://github.com/StillANixRookie/i3rice-arch/wiki/i3lch#options)|
|  3  |[Still in progress](https://github.com/StillANixRookie/i3rice-arch/wiki/i3lch#still-in-progress)|
# i3lch
- launch a program in i3 but with added perks

## Synopsis

```
i3lch [--class|-c|--instance|-i|--name|-n <class|instance|name>]
      [--exec|-e <command>]
      [--toggle|-t]
i3lch [--help|-h]
```

## Options

+ `--class|-c <class>`
	+ Focus window with class `<class>`

+ `--instance|-i <instance>`
	+ Focus window with instance `<instance>`

+ `--name|-n <name>`
	+ Focus window with name `<name>`

+ `--exec|-e <command>`
	+ Command to run if `<class|instance|name>` not found

+ `--help|-h`
	+ Print this help

## Still in progress

+ `--toggle|-t`
	+ send to scratchpad if on current workspace.
	+ bring to current workspace if not on current workspace and hidden.
	+ bring to current workspace if on current scratchpad.


