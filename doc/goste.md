### _[ master/scr/goste](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/goste)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/goste)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/goste#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/goste#synopsis)|
|  3  |[DEPENDENCIES](https://github.com/StillANixRookie/i3rice-arch/wiki/goste#dependencies)|
|  4  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/goste#options)|

__goste__ - create notes, with different types,
stored in $XDG_DESKTOP_DIR/goste

# SYNOPSIS

```
goste --create|-c|--open|-o <type>
goste --list-entries|-l|--delete-type|-D <type>
goste --list-types|-L
goste --help|-h
goste
```

# DEPENDENCIES

```
i3menu edtr urxvt banner
```

# OPTIONS

Run with no options to create defaults:  
`GOSTE_DIR`  = `$HOME/Desktop/goste`  

`--help|-h`  
Print this help

`--create|-c <type>`  
Create $GOSTE_DIR/`<type>`

`--open|-o <type>`  
Open $GOSTE_DIR/`<type>`

`--delete-type|-D <type>`  
Delete $GOSTE_DIR/`<type>`

`--list-entries|-l`  
Print contents of $GOSTE_DIR/`<type>`

`--list-types|-L <type>`  
`ls` $GOSTE_DIR


