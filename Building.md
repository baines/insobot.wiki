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

The makefile now detects if any of these dependencies are missing, and skips building the associated modules if so.
