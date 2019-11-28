### _[ master/scr/wikiud](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/wikiud)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/wikiud)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/wikiud#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/wikiud#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/wikiud#options)|
|  4  |[DESCRIPTION](https://github.com/StillANixRookie/i3rice-arch/wiki/wikiud#description)|

__wikiud__ - generates the script wikis shown in my wiki sidebars

# SYNOPSIS

```
wikiud [--user|-u <github-user>]
       [--repo|-r <repo>]
       [--source-dir|-s <source-directory>]
       [--target-dir|-t <target-directory>]
       [--base|-b <file>]
wikiud --help|-h
```

# OPTIONS

`--user|-u <github-user>`  
Your Github username. Used to correctly link to the raw script

`--repo|-r <github-user>`  
Name of the target repo. Used to correctly link to the raw script

`--source-dir|-s <source-directory>`  
Source <source-directory>, which contains your scripts

`--target-dir|-t <target-directory>`  
Target <target-directory>, usually a directory named `<repo>.wiki`, for simplicity

`--base|-b <file>`  
Base file for `_Sidebar.md`. Contains stuff you want before
the list of scripts in the wiki sidebar

`--help|-h`  
Print this help

# DESCRIPTION

Basically checks for scripts that contain the `--help` string
and redirects `<script> --help` to `<target-directory>/doc`<++>
