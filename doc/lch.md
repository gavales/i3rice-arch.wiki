### _[ master/scr/lch](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/lch)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/lch)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/lch#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/lch#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/lch#options)|
|  4  |[IN PROGRESS](https://github.com/StillANixRookie/i3rice-arch/wiki/lch#in-progress)|

__i3lch__ - launch a program in i3 but with added perks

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


