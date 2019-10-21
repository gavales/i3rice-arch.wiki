<div align="center">
	<h1>i3lch</h1>
</div>

### _[ master/scr/i3lch](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/i3lch)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/i3lch)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/i3lch#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3lch#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3lch#options)|
|  4  |[IN PROGRESS](https://github.com/StillANixRookie/i3rice-arch/wiki/i3lch#in-progress)|


# SYNOPSIS

```
i3lch [--class|-c|--instance|-i|--name|-n <class|instance|name>]
      [--exec|-e <command>]
      [--toggle|-t]
i3lch --help|-h
```

# OPTIONS

`--class|-c <class>`  
Focus window with class `<class>`

`--instance|-i <instance>`  
Focus window with instance `<instance>`

`--name|-n <name>`  
Focus window with name `<name>`

`--exec|-e <command>`  
Command to run if `<class|instance|name>` not found

`--help|-h`  
Print this help

# IN PROGRESS

`--toggle|-t`  
+ send to scratchpad if on current workspace.
+ bring to current workspace if not on current workspace and hidden.
+ bring to current workspace if on current scratchpad.


