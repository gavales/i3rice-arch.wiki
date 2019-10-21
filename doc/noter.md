<div align="center">
	<h1>noter</h1>
</div>

### _[ master/scr/noter](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/noter)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/noter)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/noter#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/noter#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/noter#options)|

stored in $XDG_DESKTOP_DIR, usually $HOME/Desktop

# SYNOPSIS

```
noter [--type|-t <note_type>] [--entry|-e <entry>]
noter --list|-l|--delete-type|-D <note_type>
noter --delete|-d <entry>
noter --list-types|-L
noter --help|-h
noter
```

# OPTIONS

Run with no options to create defaults:  
`NOTE_DIR`  = `$HOME/Desktop`  
`NOTE_TYPE` = `OTHER|NOTES|WATCHLIST|TODO`  

`--help|-h`  
Print this help

`--type|-t <note_type>`  
Create $NOTE_DIR/`<note_type>`

`--entry|-e <entry>`  
`<entry>` to add to the note

`--delete|-d <entry>`  
Delete line containing `<entry>` in note file

`--delete-type|-D <note_type>`  
Delete $NOTE_DIR/`<note_type>`

`--list|-l`  
Print contents of $NOTE_DIR/`<note_type>`

`--list-types|-L <note_type>`  
`ls` $NOTE_DIR


