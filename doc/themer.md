<div align="center">
	<h1>themer</h1>
</div>

### _[ master/scr/themer](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/themer)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/themer)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[Usage](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#usage)|
|  2  |[Dependencies](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#dependencies)|
|  3  |[Options](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#options)|
|  4  |[Scrots](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#scrots)|
|  5  |[Making Themes](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#making-themes)|
|  6  |[Generating Themes](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#generating-themes)|
|  7  |[Making Theme Template](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#making-theme-template)|
|  8  |[Applying Themes](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#applying-themes)|
- A script to change theme of configs using a theme file.
Inspired by budlabs' mondo-generator from the AUR.

## Usage

```
themer [--dark|-D|--auto-dark|-t] [--change|-c|--new|-n] <name>
themer [--getvar|-v] <variable>
themer [--list|-l] themes|vars|varmenu|default|current
themer [--force|-f] [--apply-single|-a] <directory>
themer [--apply-all|-A|--updatelist|-u]
themer --help|-h
themer
```

## Dependencies

```
rofi xsel
```

## Options

+ Run with no options to create defaults in:
	+ `$THEMER_DIR` = `$HOME/.config/themer`

+ `--change|-c <theme>`
	+ Change current theme to `<theme>`.
	If `<theme>` is empty, a rofi list of themes will be displayed.
	Requires my i3menu rofi wrapper.

+ `--apply-single|-a <directory>`
	+ Apply current theme to `<directory>`.

+ `--apply-all|-A`
	+ Apply current theme to directories listed in `$THEMER_DIR/.dirs`.

+ `--force|-f`
	+ Use with `--apply-(single|all)` to force apply a theme, since themes
	are not automatically generated from 'template_' files to speed up
	applying the theme

+ `--getvar|-v <variable>`
	+ Get `<variable>` from current theme.

+ `--new|-n <name>`
	+ Create theme `<name>`.

+ `--list|-l themes|vars|varmenu|default|current`
	+`themes`  = list themes in `$THEMER_DIR`.
	+`default` = list default variables
	+`current` = list variables specific to current theme name
	+`vars`    = list all variables in the correct syntax
	+`varmenu` = rofi list of all variables. Selected item
	is automatically copied to the clipboard. 

+ `--updatelist|-u`
	+ Update the rofi theme list

+ `--dark|-D`
	+ Dark mode (switches fgo and bg0).

+ `--auto-dark|-t <am_time>:<pm_time>`
	+ Dark/Light mode based on time of day.
	+ `<am_time>` hr to apply 'light' mode.
	+ `<pm_time>` hr to apply 'dark' mode.
	+ Uses 24-hr time format

+ `--help|-h`
	+ Display this help.

## Scrots

![gruvbox](https://github.com/StillANixRookie/i3rice-arch/wiki/themer-gruvbox.png "gruvbox")

![i3](https://github.com/StillANixRookie/i3rice-arch/wiki/themer-i3.png "i3")

![nikes](https://github.com/StillANixRookie/i3rice-arch/wiki/themer-nikes.png "nikes")

![redrock](https://github.com/StillANixRookie/i3rice-arch/wiki/themer-redrock.png "redrock")

![solarized](https://github.com/StillANixRookie/i3rice-arch/wiki/themer-solarized.png "solarized")

![Munnar Kerala India](https://github.com/StillANixRookie/i3rice-arch/wiki/MunnarKeralaIndia.jpg "gruvbox")

![Penedo do Guicho Lisbon Portugal](https://github.com/StillANixRookie/i3rice-arch/wiki/PenedodoGuichoLisbonPortugal.jpg "i3")

![Jericoacoara Brazil](https://github.com/StillANixRookie/i3rice-arch/wiki/JericoacoaraBrazil.jpg "nikes")

![Valley of Fire State Park Overton NV](https://github.com/StillANixRookie/i3rice-arch/wiki/ValleyofFireStateParkOvertonNV.jpg "redrock")

![solarized](https://github.com/StillANixRookie/i3rice-arch/wiki/WW_128000000001428569_EN.jpg "solarized")

## Making Themes

### My Default theme

```sh
$ themer --list default
name           default
guifont        $romanfont
font           CMUTypewriterText
sansfont       Lucida Sans
monofont       CMU Typewriter Text
romanfont      Luxi Mono
ltimex         1
ltimey         90
size           11
rxvtsize       12
rofifsize      12
gtk            Standard-light
gtk-icon       Tela-red-dark
cursor         Bibata_Dark_Red
conky_loc1     top_left
conky_loc2     bottom_right
acc            #285577
bg0            #CDCBCD
fg0            #302f30
red            #cc241d
ylw            #904800
blu            #004890
grn            #009048
cyn            #009090
gnt            #900048
rng            #d65d0e
```

### Create New Theme

Using themer -n will prompt to create the required
fg0 [foreground], bg0 [background] and acc [accent]
colour variables.

The rest of the variables will be taken from the
`$THEMER_DIR/_default` theme, created automatically,
when the theme is generated. The `_default` theme
can be changed as you wish.

You can also reference variables using a `$` in front
of the variable name in the theme file and you can
also mix colours.

```sh
$ cat ~/.config/themer/dosnerd
  name      dosnerd
  bg0       #DFBF9F
  acc       #d5715e
  fg0       #1F1F1F
  blu       $acc
  mix       colmix 33:$bg0 66:$acc
```

## Generating Themes

```sh
$ themer --change dosnerd
$ themer --list current
  %%name%%      dosnerd
  %%bg0%%       #DFBF9F
  %%acc%%       #d5715e
  %%fg0%%       #1F1F1F
  %%blu%%       $acc
  %%mix%%       colmix 33:$bg0 66:$acc
```

to change the current theme and generate all variables,
including fg0, bg0, and acc variations. These variations
can be seen below.

Use `themer --list vars` or `themer --list varmenu` to see
all the variables of the current theme. `rofi` is invoked
with `-normal-window` flag with the latter option so
you can have this menu open and copy variables manually:

![varmenu](https://github.com/StillANixRookie/i3rice-arch/wiki/varmenu.png "themer --list varmenu")

Add `--dark` or `--auto-dark <am_time>:<pm_time>` to
convert <theme> to a dark theme (just swaps `fg0` and `bg0`
and renames the theme to `<name>-dark`), or uses
light/dark version based on time of day, respectively.

## Making Theme Template

For example, an `.Xresources` theme:

### Setup

```sh
$ cd $HOME
$ themer --init
$ cp .Xresources .themer/template_.Xresources
$ mv .Xresources .Xresources_old        # backup!
$ tree $HOME
  /home/user
  ├── .themer
  │   └── template_.Xresources
  ├── .Xresources_old
  ├── .themer_pre
  └── .themer_post
```

### Edit the template

Here's my template_.Xresources

```sh
$ cat ~/.themer/template_.Xresources
!! vim:ft=xdefaults
! >>>> themer theme: %%name%%

#define cwhtl %%fg0%%
#define cwhtd %%acb%%
#define credd %%red%%
#define credl %%red%%
#define cgrnd %%grn%%
#define cgrnl %%grn%%
#define cylwd %%ylw%%
#define cylwl %%ylw%%
#define cblud %%blu%%
#define cblul %%blu%%
#define cgntd %%gnt%%
#define cgntl %%gnt%%
#define ccynd %%cyn%%
#define ccynl %%cyn%%
#define cblkd %%bg0%%
#define cblkl %%bg1%%

! >>>> default theme: i3

#ifndef cwhtl
	#define cwhtl #302f30
#endif
#ifndef cwhtd
	#define cwhtd #7a90a2
#endif
#ifndef credd
	#define credd #900000
#endif
#ifndef credl
	#define credl #601718
 #endif
#ifndef cgrnd
	#define cgrnd #009048
#endif
#ifndef cgrnl
	#define cgrnl #185f3c
#endif
#ifndef cylwd
	#define cylwd #904800
#endif
#ifndef cylwl
	#define cylwl #603b18
#endif
#ifndef cblud
	#define cblud #285577
#endif
#ifndef cblul
	#define cblul #2c4253
#endif
#ifndef cgntd
	#define cgntd #900048
#endif
#ifndef cgntl
	#define cgntl #60173c
#endif
#ifndef ccynd
	#define ccynd #009090
#endif
#ifndef ccynl
	#define ccynl #185f60
#endif
#ifndef cblkd
	#define cblkd #CDCBCD
#endif
#ifndef cblkl
	#define cblkl #b9b7b9
#endif

! >>>> 1vars

#define fontname  %%font%%
#define fontsize  %%rxvtsize%%
#define fontsize2 %%rxvtsize%%

! >>>> 2colorvars

*background:             cblkd
*foreground:             cwhtl
*fading:                 30
*fadeColor:              black
*cursorColor:            credd
*pointerColorBackground: cblkd
*pointerColorForeground: ccynd
*border:                 cblkd

*color0:                 cblkd
*color1:                 credd
*color2:                 cgrnd
*color3:                 cylwd
*color4:                 cblud
*color5:                 cgntd
*color6:                 ccynd
*color7:                 cwhtd
*color8:                 cblkl
*color9:                 credl
*color10:                cgrnl
*color11:                cylwl
*color12:                cblul
*color13:                cgntl
*color14:                ccynl
*color15:                cwhtl
```

The variables from the current theme can be listed using
`themer --list vars`, and are to be referenced with:
`%%<variable>%%`.

Add RGB after a colour name to get its RGB value
in "R, G, B" form eg. `%%bg0RGB%%`.

Use `@@color@@` instead of `%%color%%` to get hex color
without '#'. Useful for `#AARRGGBB` colours.

The .themer_pre and .themer_post bash scripts in
the `<directory>` are used to do things before/after
applying the theme eg. reload the .Xresources file
(below) etc.  These scripts have the current theme name,
eg. `dosnerd`, as their first argument. Obviously, the
shebang can be changed. My `.Xresources` .themer_post
is shown below.

### `.themer_pre` & `.themer_post`

```sh
#!/usr/bin/env bash

XRS=$HOME/.Xresources

cat ".themer/${1}/.Xresources" | sed "s/\%\%.*\%\%//g" > $XRS
xrdb -load $XRS
kill -1 $(pidof urxvtd)
```

## Applying Themes

### `--apply-single`

```sh
themer -a $HOME
```

to apply the theme to each template in `$HOME/.themer`.

### `--apply-all`

```sh
themer --apply-all
```

to apply theme to all directories listed in
`$THEMER_DIR/.dirs`

### The result

Both of the above options will result in the following
directory structure for our dosnerd theme `.Xresources`
example. Both options will also run the `.themer_pre`
& `.themer_post` scripts too.

```sh
$ cd $HOME
$ tree $HOME
  /home/user
  ├── .themer
  │   ├── dosnerd
  │   │   └── .Xresources
  │   ├── dosnerd-dark
  │   │   └── .Xresources
  │   └── template_.Xresources
  ├── .Xresources_old
  ├── .Xresources               # the new .Xresources!
  ├── .themer_pre
  └── .themer_post
```

