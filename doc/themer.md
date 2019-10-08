# [themer](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/themer)

# themer
- A script to change theme of configs using a theme file.
Inspired by budlabs' mondo-generator from the AUR.

## Usage

```
themer [--change|-c|--new|-n] <name> [--dark|-D|--auto-dark|-t]
themer [--getvar|-v] <variable>
themer [--list|-l] themes|vars|vars-rofi|defaults
themer [--apply-single|-a] <directory>
themer [--apply-all|-A|--updatelist|-u]
themer --help|-h
themer
```

## Options

+ Run with no options to create defaults in:
	+ $THEMER_DIR = $HOME/.config/themer.

+ `--change|-c <theme>`
	+ Change current theme to `<theme>`.
	If `<theme>` is empty, a rofi list of themes will be displayed.
	Requires my i3menu rofi wrapper.

+ `--apply-single|-a <directory>`
	+ Apply current theme to `<directory>`.

+ `--apply-all|-A`
	+ Apply current theme to directories listed in $THEMER_DIR/.dirs.

+ `--getvar|-v <variable>`
	+ Get `<variable>` from current theme.

+ `--new|-n <name>`
	+ Create theme `<name>`.

+ `--list|-l themes|vars|vars-rofi|defaults`
	+ themes = list themes in $THEMER_DIR.
	+ defaults = list default variables
	+ vars = list vars of current theme.
	+ vars-rofi = rofi list of variables in current theme.

+ `--updatelist|-u`
	+ Update rofi theme list for -c.

+ `--dark|-D`
	+ Dark mode (switches fgo and bg0).

+ `--auto-dark|-t <am_time>:<pm_time>`
	+ Dark/Light mode based on time of day.
	+ `<am_time>` hr to apply 'light' mode.
	+ `<pm_time>` hr to apply 'dark' mode.
	+ Uses 24-hr time format

+ `--help|-h`
	+ Display this help.


## Making Themes

### My Default theme

```
$ themer --list defaults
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
$THEMER_DIR/.default theme, created automatically,
when the theme is generated. The .default theme
can be changed as you wish.

You can also reference variables using a '$' in front
of the variable name in the theme file and you can
also mix colours.

```
$ cat ~/.config/themer/dosnerd
name      dosnerd
bg0       #DFBF9F
acc       #d5715e
fg0       #1F1F1F
blu       $acc
mix       colmix 33:$bg0 66:$acc
```

## Generating Themes

```
themer --change <theme>
```

to change the current theme and generate all variables,
including fg0, bg0, and acc variations

## Making Theme Template

To make a theme template, cd into the desired config
`<directory>`, duplicate the file(s) you wish to
template with the "template_" prefix, and replace
all colors or other things with the variables
in the current theme eg. the `spicetify` theme
and part of my i3config below:

```
$ cat ~/.config/spicetify/Themes/Themer/template_color.ini
[Base]
main_fg                               = @@acf@@
secondary_fg                          = @@acc@@
main_bg                               = @@bg0@@
sidebar_and_player_bg                 = @@bg0@@
cover_overlay_and_shadow              = @@fg0@@
indicator_fg_and_button_bg            = @@grn@@
pressing_fg                           = @@acf@@
slider_bg                             = @@bg1@@
sidebar_indicator_and_hover_button_bg = @@fg1@@
scrollbar_fg_and_selected_row_bg      = @@bg0@@
pressing_button_fg                    = @@fg2@@
pressing_button_bg                    = @@fg1@@
selected_button                       = @@fg1@@
miscellaneous_bg                      = @@fg2@@
miscellaneous_hover_bg                = @@fg3@@
preserve_1                            = @@bg3@@

$ cat ~/.config/i3/template_vars
# >>>> MAIN
set $font1 %%romanfont%%
set $font2 FontAwesome
set $font3 monaco
set $fonts %%size%%

font pango:$font1,$font2 $fonts

set $home      /home/gavarch
set $scr       scr
set $scrpic    scrpic
set $scrmus    scrmus

set $term      urxvtc
set $browser   google-chrome-beta
set $brightinc light -A 10
set $brightdec light -U 10
set $nat       eDP1
set $vga       VGA1
set $hdm       HDMI1
set $kb        gb

set $mediaw    492
set $mediaw2   492
set $mediah    299
set $mediah2   389
```

The variables are to be referenced with: `%%<variable>%%`.
Add RGB after colour name to get its RGB value
in "R, G, B" form eg. `%%bg0RGB%%`. Use `@@color@@` instead
of `%%color%%` to get hex color without '#'. Useful for
`#AARRGGBB` colors.

Create _pre-apply and _post-apply bash scripts in
the `<directory>` to eg. reload i3 etc. before/after
applying a theme.

```
themer -a <directory>
```

to apply the theme to each template in `<directory>`.

```
themer --apply-all
```

to apply theme to all directories listed in
$THEMER_DIR/.dirs

