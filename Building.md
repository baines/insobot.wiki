# Building

insobot can be built on Linux with a recent version of gcc or clang via GNU make.

Just run `make` and the insobot executable will be built in the top-level directory, and the modules into a modules subdirectory that is created if necessary.

## Dependencies

The main executable depends on:
+ libircclient
+ libcurl

Certain modules have additional dependencies:

+ mod_linkinfo, mod_twitch, mod_quotes and mod_imgmacro:
    - libyajl

+ mod_markov:
    - zlib

+ mod_imgmacro:
    - libcairo

By default, the makefile will try to build all the modules, and so requires all the above libraries.
If you want to avoid building with some of these dependencies (because you don't need the associated modules), then currently you'll have to remove the corresponding .c files and -l lines from the makefile.
