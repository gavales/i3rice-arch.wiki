### _[ master/scr/edtr](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/edtr)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/edtr)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/edtr#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/edtr#synopsis)|
|  3  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/edtr#options)|
|  4  |[MORE](https://github.com/StillANixRookie/i3rice-arch/wiki/edtr#more)|

__edtr__ - vim server wrapper using `rxvt-unicode`

# SYNOPSIS

```
edtr [--server|-s <name>] [--fontsize|-S <integer>] <file>
edtr --help|-h
```

# OPTIONS

`--server|-s <name>`  
`--servername` changed to `<name>`.
Default `--servername` is 'edtr'.

`--help|-h`  
Print this help

# MORE

`edtr` will also decide the `--servername` based
on filetype (from `file` output) and file extension:

|  Filetype      |  servername  |  urxvt instance name  |
| --------------:|:------------ |:--------------------- |
| `Bourne-Again` | `bash-edtr`  | `bash - edtr`         |

|  Extension    |  servername    |  urxvt instance name  |
| -------------:|:-------------- |:--------------------- |
| `Xres*/Xdef*` | `edtr-Xfiles`  | `Xfiles - edtr`       |
| `*conf*`      | `edtr-configs` | `configs - edtr`      |
| `*bash*`      | `edtr-bash`    | `bash - edtr`         |
| `sh`          | `edtr-sh`      | `sh - edtr`           |
| `*vim*`       | `edtr-vim`     | `vim - edtr`          |
| `yaml`        | `edtr-yaml`    | `yaml - edtr`         |
| `html`        | `edtr-html`    | `html - edtr`         |
| `py`          | `edtr-py`      | `py - edtr`           |
| `ms`          | `edtr-groff`   | `groff - edtr`        |
| `css`         | `edtr-css`     | `css - edtr`          |
| `md|rmd`      | `edtr-md`      | `md - edtr`           |
| `bib`         | `edtr-bib`     | `bib - edtr`          |
| `tex`         | `edtr-tex`     | `tex - edtr`          |
