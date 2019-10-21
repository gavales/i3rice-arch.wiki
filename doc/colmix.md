<div align="center">
	<h1>colmix</h1>
</div>

### _[ master/scr/colmix](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/colmix)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/colmix)_
|     | Table of Contents |
|:---:|:--- |
|  1  |[NAME](https://github.com/StillANixRookie/i3rice-arch/wiki/colmix#name)|
|  2  |[SYNOPSIS](https://github.com/StillANixRookie/i3rice-arch/wiki/colmix#synopsis)|
|  3  |[EXAMPLE](https://github.com/StillANixRookie/i3rice-arch/wiki/colmix#example)|
|  4  |[OPTIONS](https://github.com/StillANixRookie/i3rice-arch/wiki/colmix#options)|


# SYNOPSIS

```
colmix [--hex|-x|--rgb|-r|--verbose|-v] <ratio1>:<color1> <ratio2>:<color2>
colmix --help|-h
```

# EXAMPLE

```sh
$ colmix 50:#00ff00 50:#002b36
  00951b
  0, 149, 27
```

So ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) #00ff00 +
   ![#002b36](https://placehold.it/15/002b36/000000?text=+) #002b36 =
   ![#00951b](https://placehold.it/15/00951b/000000?text=+) #00951b!

# OPTIONS

Final argument has to be `<ratio1>:<color1> <ratio2>:<color2>`  
+ eg. `50:#000000 50:#ffffff`  
+ Ratios are percentages, so `<ratio1> + <ratio2> = 100`

`--hex|-x`  
Print final color in hex

`--rgb|-r`  
Print final color in rgb

`--verbose|-v`  
Print input colors and rgb versions as well

`--help|-h`  
Print this help


