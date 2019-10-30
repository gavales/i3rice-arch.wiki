<div align="center">
	<h1>gwc</h1>
</div>

### _[ master/scr/gwc](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/gwc)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/gwc)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/gwc#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/gwc#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/gwc#options)|


# SYNOPSIS

```
gwc [--wallpaper|-w <path|name|random|previous|next>]
    [--next|-n] [--previous|-p] [--random|-r]
    [--tint|-t|--blur|-b]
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
+ `<path>` - path to a picture
+ `<name>` - name of wallpaper stored in `$GWCDIR/normal`

`--previous|-p`  
previous wallpaper in history

`--next|-p`  
next wallpaper in history

`--random|-p`  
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


