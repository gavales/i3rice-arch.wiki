### _[ master/scr/themer](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/themer)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/themer)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#synopsis)|
|  3  |[DEPENDENCIES](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#dependencies)|
|  4  |[EXAMPLES](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#examples)|
|  5  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#options)|
|  6  |[MAKING THEMES](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#making-themes)|
|  7  |[GENERATING THEMES](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#generating-themes)|
|  8  |[MAKING THEME TEMPLATE](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#making-theme-template)|
|  9  |[APPLYING THEMES](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#applying-themes)|
|  10  |[WALLS](https://github.com/StillANixRookie/i3rice-arch/wiki/themer#walls)|

__themer__ - A script to change theme of configs using a theme file.
Inspired by budlabs' `mondo-generator` from the AUR.

# SYNOPSIS

```
themer [--dark|-D]
       [--auto-dark|-t <am_time:pm_time>]
       --change|-c <name>
themer --new|-n <name>
themer --getvar|-v <variable>
themer --list|-l themes|thememenu|vars|varmenu|default|current
themer [--force|-f] --init|-i <directory>
themer [--force|-f] --apply-single|-a <directory>
themer --apply-all|-A
themer --clean|-C <directory>
themer --updatelist|-u
themer --help|-h
themer
```

# DEPENDENCIES

`dmenu` (my build), `dmrap` - for gui menus
`xsel` - copying variable for `--list varmenu`

# EXAMPLES

[[/images/themer-gruvbox.png|gruvbox]]
[[/images/themer-i3.png|i3]]
[[/images/themer-nikes.png|nikes]]
[[/images/themer-redrock.png|redrock]]
[[/images/themer-solarized.png|solarized]]

# OPTIONS

Run with no options to create defaults in `THEMER_DIR`  
`$THEMER_DIR` = `$HOME/.config/themer`

`--change|-c <theme>`  
Change current theme to `<theme>`.
If `<theme>` is empty, a rofi list of themes will be displayed.

`--apply-single|-a <directory>`  
Apply current theme to `<directory>`.

`--apply-all|-A`  
Apply current theme to directories listed in `$THEMER_DIR/.dirs`.

`--force|-f`  
Use with `--apply-(single|all)` to force apply a theme,
since themes are not automatically generated from
'template_' files to speed up applying the theme

`--dark|-D`  
Dark mode (switches fgo and bg0).

`--auto-dark|-t <am_time>:<pm_time>`  
Dark/Light mode based on time of day.  
Uses 24-hr time format

+ `<am_time>` hr to apply 'light' mode.
+ `<pm_time>` hr to apply 'dark' mode.

`--getvar|-v <variable>`  
Get `<variable>` from current theme.

`--new|-n <name>`  
Create theme `<name>`.

`--list|-l themes|vars|varmenu|default|current`

|     | Description |
|:--- |:--- |
| `themes`    | list themes in `$THEMER_DIR` |
| `default`   | list default variables (from `$THEMER_DIR/_def`) |
| `current`   | list variables specific to current theme name (from `$THEMER_DIR/_current`) |
| `vars`      | list all variables in the correct syntax (from `$THEMER_DIR/.allvars`) |
| `varmenu`   | rofi list of all variables. Selected item is automatically copied to the clipboard |
| `thememenu` | rofi list of all themes. Selected theme is output |

`--updatelist|-u`  
Update the rofi theme list

`--clean|-C <directory>`  
Remove all the generated theme files in
`<directory>/.themer/<name>`. If no `<directory>`
is specified, then all directories in `$THEMER_DIR/_dirs`

`--help|-h`  
Display this help.

# MAKING THEMES

## My Default theme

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

## Create New Theme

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

# GENERATING THEMES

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

to change the current theme and generate all variables.
If no theme is specified, you are prompted with the below
rofi menu:

[[/images/thememenu.png|themer --change]]

including fg0, bg0, and acc variations. These variations
can be seen below.

Use `themer --list vars` or `themer --list varmenu` to see
all the variables of the current theme. `rofi` is invoked
with `-normal-window` flag with the latter option so
you can have this menu open and copy variables manually:

[[/images/varmenu.png|themer --list varmenu]]

Add `--dark` or `--auto-dark <am_time>:<pm_time>` to
convert <theme> to a dark theme (just swaps `fg0` and `bg0`
and renames the theme to `<name>-dark`), or uses
light/dark version based on time of day, respectively.

# MAKING THEME TEMPLATE

For example, an `.Xresources` theme:

## Setup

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
  ├── .themer_post
  ┊
```

## Edit the template

Here's my template_.Xresources

```sh
$ cat ~/.themer/template_.Xresources
!! vim:ft=xdefaults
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
#define fontname  %%font%%
#define fontsize  %%rxvtsize%%
#define fontsize2 %%rxvtsize%%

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

## `.themer_pre` & `.themer_post`

The .themer_pre and .themer_post bash scripts in
the `<directory>` are used to do things before/after
applying the theme eg. reload the .Xresources file
(below) etc.  These scripts have the current theme name,
eg. `dosnerd`, as their first argument. Obviously, the
shebang can be changed. My `.Xresources` .themer_post
is shown below.

```sh
#!/usr/bin/env bash
#requires you to use urxvtd & urxvtc
#see budlabs "Let's Linux #021: urxvt reload-config"
#https://www.youtube.com/watch?v=37jo_x6bXBk

XRS=$HOME/.Xresources

cat ".themer/${1}/.Xresources" | sed "s/\%\%.*\%\%//g" > $XRS
xrdb -load $XRS
kill -1 $(pidof urxvtd)
```

# APPLYING THEMES

## `--apply-single`

```sh
themer -a $HOME
```

to apply the theme to each template in `$HOME/.themer`.

## `--apply-all`

```sh
themer --apply-all
```

to apply the current theme to all directories in
`$THEMER_DIR/_dirs`. Running `themer --init <directory>`
automatically adds `<directory>` to this file, and if
the `--force` flag is added, 'FORCE `<directory>`' is
added to `$THEMER_DIR/_dirs`, to force-apply of the
current theme to a specific `<directory>`.

## The result

Both of the above options will result in the following
directory structure for our dosnerd theme `.Xresources`
example. Both options will also run the `.themer_pre`
& `.themer_post` scripts too.

```sh                          │
$ cd $HOME                     │
$ tree $HOME                   │
  /home/user                   │
  ├── .themer                  │
  │   ├── dosnerd              │
  │   │   └── .Xresources      │
  │   ├── dosnerd-dark         │
  │   │   └── .Xresources      │
  │   └── template_.Xresources │
  ├── .Xresources_old          │
  ├── .Xresources              │ # the new .Xresources!
  ├── .themer_pre              │
  ├── .themer_post             │
  ┊                            │
```

# WALLS

[[/images/MunnarKeralaIndia.jpg|gruvbox]]
[[/images/PenedodoGuinchoLisbonPortugal.jpg|i3]]
[[/images/JericoacoaraBrazil.jpg|nikes]]
[[/images/ValleyofFireStateParkOvertonNV.jpg|redrock]]
[[/images/WW_128000000001428569_EN.jpg|solarized]]

