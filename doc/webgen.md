### _[ master/scr/webgen](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/webgen)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/webgen)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/webgen#name)|
|  2  |[DEPENDENCIES](https://github.com/StillANixRookie/i3rice-arch/wiki/webgen#dependencies)|
|  3  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/webgen#synopsis)|
|  4  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/webgen#options)|

__webgen__ - manage a static website,
               using `pandoc` + `markdown`

# DEPENDENCIES

```
pandoc
```

# SYNOPSIS

```
webgen --gensite|-g|--pushsite|-s
webgen --newpage|-n|--newpost|-p <name>
webgen --help|-h
```

# OPTIONS

`--gensite|-g`  
Generates website in `local/` folder.  
The links will still be local so you can still
view your changes locally.

`--pushsite|-s`  
Runs `.webgen` script to upload the site to
wherever you want. Put anything you want in the script

`--newpage|-n <name>`  
Create a new page

`--newpost|-p <name>`  
Create a new blog post

`--help`  
Displays this help

