### _[ master/scr/pbcat](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/pbcat)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/pbcat)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/pbcat#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/pbcat#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/pbcat#options)|

__pbcat__ - script to create lots of polybar ipc modules

# SYNOPSIS

```
pbcat [--foreground|-f <hex>]
      [--background|-b <hex>]
      [--invert|-i]
      --module|-m <module>
      <text>
pbcat --help|-h
```

# OPTIONS

Final argument is `<text>` to print to `<module>`.
All modules are stored in `$HOME/.config/pbcat`.

`--module|-m <module>`  
`<module>` to update

`--foreground|-f <hex>`  
Foreground colour

`--background|-b <hex>`  
Background colour

`--invert|-i`  
Invert foreground and background colours

`--help|-h`  
Print this help


