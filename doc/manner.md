### _[ master/scr/manner](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/manner)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/manner)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#synopsis)|
|  3  |[DEPENDENCIES](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#dependencies)|
|  4  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#options)|
|  5  |[DESCRIPTION](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#description)|

__manner__ - generates man pages for scripts

# SYNOPSIS

```
manner [--source-directory|-d <source-directory>]
       [--man-directory|-m <man-directory>]
       [--install|-i copy|link]
manner --delete|-D
manner --script|-s <script>
manner --help|-h
```

# DEPENDENCIES

```
pandoc
```

# OPTIONS

`--source-directory|-d <source-directory>`  
Directory that contains your source scripts

`--man-directory|-m <man-directory>`  
Directory to output your new manpages

`--install|-i copy|link`  
Install all the manpages in `<source-directory>`man to
`/usr/share/man/man1` if they do not already exist.  
Argument to this option determines whether the scripts
are copied or linked.

`--delete|-D`  
Delete all occurences of generated manpages from `/usr/share/man/man1`

`--script|-s <script>`  
Call specified `<script>` with `--help` flag, and convert
the output to a man page with `pandoc -s -t man`

`--help|-h`  
Print this help

# DESCRIPTION

Looks for all scripts in `<source-directory>` that
contain a `--help` string, and pipe `<script> --help`
through `pandoc -s -t man` and redirect the output to
a manpage named `<script>.1` in `<man-directory>`

> NOTE THAT THIS ONLY WORKS BECAUSE ALL MY HELP FUNCTIONS
> ARE WRITTEN IN `markdown`. All precode is converted to bold
> text.

The `--install` flag can be used to install the manpages in
`<man-directory>` to `/usr/share/man/man1`

__In progress__  
The `--script` flag can be used to automatically pipe the
output of the specified script to a man page.

