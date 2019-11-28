### _[ master/scr/cmkd](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/cmkd)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/cmkd)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/cmkd#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/cmkd#synopsis)|
|  3  |[DEPENDENCIES](https://github.com/StillANixRookie/i3rice-arch/wiki/cmkd#dependencies)|
|  4  |[EXAMPLE](https://github.com/StillANixRookie/i3rice-arch/wiki/cmkd#example)|
|  5  |[A markdown file](https://github.com/StillANixRookie/i3rice-arch/wiki/cmkd#a-markdown-file)|

__cmkd__ - compile markdown files with pandoc by parsing the yaml header

# SYNOPSIS

```
cmkd <file>.md
cmkd --help|-h
```

# DEPENDENCIES

```
pandoc
```

# EXAMPLE

```markdown
---
title: __Title__
subtitle: _Subtitle_
author: Author
theme: CambridgeUS
#output pdf html word beamer  <<< specify output(s)
#css    style.css             <<< full path to css for html output
#engine xelatex               <<< TeX engine for normal pdf
#bib    bibliography.bib      <<< full path to bibliography
#yaml   settings.yaml         <<< full path to yaml file for additional settings
#docx   reference.docx        <<< full path to word document template
---

# A markdown file

+ bullet
	+ bullet
		+ bullet
+ bullet
+ bullet

```


