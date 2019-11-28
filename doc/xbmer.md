### _[ master/scr/xbmer](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/xbmer)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/xbmer)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/xbmer#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/xbmer#synopsis)|
|  3  |[DESCRIPTION](https://github.com/StillANixRookie/i3rice-arch/wiki/xbmer#description)|

__xbmer__ - `xsetroot` front-end for setting bitmap pattern
wallpapers.

# SYNOPSIS

```
xbmer [--pattern|-p <pattern>.xbm]
      [--bg|-b <backgroundhex>]
      [--fg|-f <foregroundhex>]
xber --help|-h
```

# DESCRIPTION

Obviously depends on `xsetroot`, and can't be used with
`compton`, until `hsetroot` can use `.xbm` files!  
`.xbm` files stored in `~/Pictures/xbm` by default.

