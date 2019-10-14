<div align="center">
	<h1>colmix</h1>
</div>

### _[ master/scr/colmix](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/colmix)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/colmix)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[Usage](https://github.com/StillANixRookie/i3rice-arch/wiki/colmix#usage)|
|  2  |[Example](https://github.com/StillANixRookie/i3rice-arch/wiki/colmix#example)|
|  3  |[Options](https://github.com/StillANixRookie/i3rice-arch/wiki/colmix#options)|
- Script to mix 2 hex colors

## Usage

```
colmix [--hex|-x|--rgb|-r] '<ratio1>:<color1> <ratio2>:<color2>'
colmix --help|-h
```

## Example

```sh
$ colmix 50:#ffffff 50:#002b36
  7f959a
  127, 149, 154
```

So <span style="background-color: #ffffff">#ffffff</span> +
   <span style="background-color: #002b36">#002b36</span> =
   <span style="background-color: #7f959a">#7f959a</span>.

So you get the colour `#7f959a`

## Options

+ Final argument has to be `<ratio1>:<color1> <ratio2>:<color2>`
	+ eg. `50:#000000 50:#ffffff`
	+ Ratios are percentages, so `<ratio1> + <ratio2> = 100`

+ `--hex|-x`
	+ Print final color in hex

+ `--rgb|-r`
	+ Print final color in rgb

+ `--help|-h`
	+ Print this help


