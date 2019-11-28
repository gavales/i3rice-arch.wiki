### _[ master/scr/gwc](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/gwc)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/gwc)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/gwc#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/gwc#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/gwc#options)|

__gwc__ - A script to set wallpaper, with other features.

# SYNOPSIS

```
gwc [--wallpaper|-w <path|name|color|random|previous|next>]
    [--next|-n] [--previous|-p] [--random|-r]
    [--tint|-t <hex_color>] [--blur|-b]
gwc --add|-a <directory|path>
gwc --list|-l
gwc --rename|-R '<oldname> <newname>'
gwc --delete|-d '<name>'
gwc --help|-h
gwc
```

# OPTIONS

Run with no options to create default directories:  
+ `$GWCDIR/(normal|blur|cols)`
+ Default `gwc` database: `GWCDIR` = `$XDG_PICTURES_DIR/gwc`

`--wallpaper|-w <path|name|random|previous|next>`  
Wallpaper to set:

+ `<path>`      - path to a picture
+ `<name>`      - name of wallpaper stored in `$GWCDIR/normal`
+ `<hex_color>` - When the argument to this flag starts with
a `<hex_color>`, `gwc` uses `hsetroot` to tile the wallpaper
`$GWCDIR/white` (by default), and tint it to the specified
`<hex_color>`. If the argument is eg. `<hex_color>-paper`, then
`gwc` finds and uses `$GWCDIR/white-paper` as the tiled image
instead.
+ `<previous>`  - previous wallpaper in history
+ `<next>`      - next wallpaper in history
+ `<random>`    - Choose a random wallpaper in `$GWCDIR/normal`

`--previous|-p`  
previous wallpaper in history

`--next|-n`  
next wallpaper in history

`--random|-r`  
Choose a random wallpaper in `$GWCDIR/normal`

`--tint|-t <hex_color>`  
Tint color of wallpaper, Hexadecimal color Eg. #002b36

`--add|-a <directory|path>`  
Add walls from `<directory>`, add the wallpaper in
`<path>`, or if there's no argument, check for pictures
in the working directory and add those to `$GWCDIR`

`--list|-l`  
View all wallpapers in the database

`--blur|-b`  
Toggle blur

`--rename|-r '<oldname> <newname>'`  
Rename `<oldname>` wallpaper to `<newname>`.
If only there is only one argument, the current
wallpaper is renamed to that argument.

`--delete|-d <name>`  
Remove `<name>` wallpaper from `$GWCDIR/(normal|blur)`
If `<name>` is empty, the current wallpaper is
removed.

`--help|-h`  
Print this help


