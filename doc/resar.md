### _[ master/scr/resar](https://github.com/StillANixRookie/i3rice-arch/blob/master/scr/resar)_
### _[ raw ](https://raw.githubusercontent.com/StillANixRookie/i3rice-arch/master/scr/resar)_
|     | Table of Contents |
|:---:|:--- |
GNU bash, version 5.0.18(1)-release (x86_64-pc-linux-gnu)
These shell commands are defined internally.  Type `help' to see this list.
Type `help name' to find out more about the function `name'.
Use `info bash' to find out more about the shell in general.
Use `man -k' or `info' to find out more about commands not in this list.

A star (*) next to a name means that the command is disabled.

 job_spec [&]                      history [-c] [-d offset] [n] o>
 (( expression ))                  if COMMANDS; then COMMANDS; [ >
 . filename [arguments]            jobs [-lnprs] [jobspec ...] or>
 :                                 kill [-s sigspec | -n signum |>
 [ arg... ]                        let arg [arg ...]
 [[ expression ]]                  local [option] name[=value] .>
 alias [-p] [name[=value] ... ]    logout [n]
 bg [job_spec ...]                 mapfile [-d delim] [-n count] >
 bind [-lpsvPSVX] [-m keymap] [->  popd [-n] [+N | -N]
 break [n]                         printf [-v var] format [argume>
 builtin [shell-builtin [arg ...>  pushd [-n] [+N | -N | dir]
 caller [expr]                     pwd [-LP]
 case WORD in [PATTERN [| PATTER>  read [-ers] [-a array] [-d del>
 cd [-L|[-P [-e]] [-@]] [dir]      readarray [-d delim] [-n count>
 command [-pVv] command [arg ...>  readonly [-aAf] [name[=value] >
 compgen [-abcdefgjksuv] [-o opt>  return [n]
 complete [-abcdefgjksuv] [-pr] >  select NAME [in WORDS ... ;] d>
 compopt [-o|+o option] [-DEI] [>  set [-abefhkmnptuvxBCHP] [-o o>
 continue [n]                      shift [n]
 coproc [NAME] command [redirect>  shopt [-pqsu] [-o] [optname ..>
 declare [-aAfFgilnrtux] [-p] [n>  source filename [arguments]
 dirs [-clpv] [+N] [-N]            suspend [-f]
 disown [-h] [-ar] [jobspec ... >  test [expr]
 echo [-neE] [arg ...]             time [-p] pipeline
 enable [-a] [-dnps] [-f filenam>  times
 eval [arg ...]                    trap [-lp] [[arg] signal_spec >
 exec [-cl] [-a name] [command [>  true
 exit [n]                          type [-afptP] name [name ...]
 export [-fn] [name[=value] ...]>  typeset [-aAfFgilnrtux] [-p] n>
 false                             ulimit [-SHabcdefiklmnpqrstuvx>
 fc [-e ename] [-lnr] [first] [l>  umask [-p] [-S] [mode]
 fg [job_spec]                     unalias [-a] name [name ...]
 for NAME [in WORDS ... ] ; do C>  unset [-f] [-v] [-n] [name ..>
 for (( exp1; exp2; exp3 )); do >  until COMMANDS; do COMMANDS; d>
 function name { COMMANDS ; } or>  variables - Names and meanings>
 getopts optstring name [arg]      wait [-fn] [id ...]
 hash [-lr] [-p pathname] [-dt] >  while COMMANDS; do COMMANDS; d>
 help [-dms] [pattern ...]         { COMMANDS ; }

681 597
677 573

i3-msg -q resize set width
i3-msg -q resize set height
