<div align="center">
	<h1>manner</h1>
</div>

### _[ master/scr/manner](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/manner)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/manner)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#synopsis)|
|  3  |[DESCRIPTION](https://github.com/StillANixRookie/i3rice-arch/wiki/manner#description)|


# SYNOPSIS

```
manner --directory|-d <directory>
manner --script|-s <script>
manner [--help|-h]
```

# DESCRIPTION

All my bash scripts that have a help function are just
called with the `--help` flag and the output piped to
`pandoc -s -t man`, and that output redirected to the
directory <directory>man. The default directory is
`$HOME/scr`, so the resulting manpages will be redirected
to the appropriate file in `$HOME/scrman`.

Note that this only works because all my help functions
are written in markdown.

The `--script` flag can be used to automatically pipe the
output of the specified script to a man page.

