<div align="center">
	<h1>cmkd</h1>
</div>

### _[ master/scr/cmkd](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/cmkd)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/cmkd)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[Synopsis](https://github.com/StillANixRookie/i3rice-arch/wiki/cmkd#synopsis)|
|  2  |[Example](https://github.com/StillANixRookie/i3rice-arch/wiki/cmkd#example)|
# cmkd
- compile markdown files with pandoc by parsing the yaml header

## Synopsis

```
cmkd <file>.md
cmkd [--help|-h]
```

## Example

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


