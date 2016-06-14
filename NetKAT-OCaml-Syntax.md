You have two options for creating SDN applications in OCaml:

* The NetKAT Surface Syntax can be used as a camlp4 extension.
* You can create NetKAT predicates and policies through function calls.

## NetKAT With camlp4 Syntax Extension

This option is the easier, but uses camlp4 which has been effectively deprecated by the OCaml programming community.  To use it in the Frenetic User VM, simply compile your program with the supplied `netkat-build` command.  This loads the syntax extension and applies it to your code.

