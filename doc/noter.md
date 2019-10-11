### _[ master/scr/noter](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/noter)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/noter)_
|     | Table of Contents |
|:---:|:--- |

|  1  |[Usage](https://github.com/StillANixRookie/i3rice-arch/wiki/noter#usage)|
Usage

```
noter [--type|-t] <note_type> [--entry|-e] <entry>
noter [--list|-l|--delete-type|-D] <note_type>
noter [--delete|-d] <entry>
noter --list-types|-L
noter --help|-h
noter
```

|  2  |[Options](https://github.com/StillANixRookie/i3rice-arch/wiki/noter#options)|
Options

+ Run with no options to create defaults:
	+ NOTE_DIR  = $XDG_DESKTOP_DIR
	+ NOTE_TYPE = OTHER|NOTES|WATCHLIST|TODO

+ `--help|-h`
	+ Print this help

+ `--type|-t <note_type>`
	+ Create $NOTE_DIR/`<note_type>`

+ `--entry|-e <entry>`
	+ `<entry>` to add to the note

+ `--delete|-d <entry>`
	+ Delete line containing `<entry>` in note file

+ `--delete-type|-D <note_type>`
	+ Delete $NOTE_DIR/`<note_type>`

+ `--list|-l`
	+ Print contents of $NOTE_DIR/`<note_type>`

+ `--list-types|-L <note_type>`
	+ `ls` $NOTE_DIR


# noter
- create notes, with different entries, stored in $XDG_DESKTOP_DIR

## Usage

```
noter [--type|-t] <note_type> [--entry|-e] <entry>
noter [--list|-l|--delete-type|-D] <note_type>
noter [--delete|-d] <entry>
noter --list-types|-L
noter --help|-h
noter
```

## Options

+ Run with no options to create defaults:
	+ NOTE_DIR  = $XDG_DESKTOP_DIR
	+ NOTE_TYPE = OTHER|NOTES|WATCHLIST|TODO

+ `--help|-h`
	+ Print this help

+ `--type|-t <note_type>`
	+ Create $NOTE_DIR/`<note_type>`

+ `--entry|-e <entry>`
	+ `<entry>` to add to the note

+ `--delete|-d <entry>`
	+ Delete line containing `<entry>` in note file

+ `--delete-type|-D <note_type>`
	+ Delete $NOTE_DIR/`<note_type>`

+ `--list|-l`
	+ Print contents of $NOTE_DIR/`<note_type>`

+ `--list-types|-L <note_type>`
	+ `ls` $NOTE_DIR


