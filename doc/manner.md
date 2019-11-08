<div align="center">
	<h1>manner</h1>
</div>

### _[ master/scr/manner](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/manner)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/manner)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#synopsis)|
|  3  |[DEPENDENCIES](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#dependencies)|
|  4  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#options)|
|  5  |[DESCRIPTION](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#description)|


# SYNOPSIS

```
manner [--directory|-d <directory>] [--install|-i copy|link]
       [--delete|-D]
manner --script|-s <script>
manner --help|-h
```

# DEPENDENCIES

```
pandoc
```

# OPTIONS

`--directory|-d <directory>`  
Change target directory

`--delete|-D`  
Delete all occurences of your scripts' installed manpages

`--script|-s <script>`  
Call specified `<script>` with `--help` flag, and convert
the output to a man page with `pandoc -s -t man`.

`--install|-i copy|link`  
Install all the manpages in `<directory>`man to
`/usr/share/man/man1` if they do not already exist.  
Argument to this option determines whether the scripts
are copied or linked.

`--help|-h`  
Print this help

# DESCRIPTION

All my bash scripts that have a help function are just
called with the `--help` flag and the output piped to
`pandoc -s -t man`, and that output redirected to the
directory `<directory>`man. The default directory is
`$HOME/scr`, so the resulting manpages will be
redirected to the appropriate file in `$HOME/scrman`.

Note that this only works because all my help functions
are written in markdown. All precode is converted to bold
text.

The `--script` flag can be used to automatically pipe the
output of the specified script to a man page.

