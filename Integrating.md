`debugfile.inc` is somewhat unorthodox as far as RGBDS libraries go, as it requires **build system** integration.

The macros actually do nothing, unless a symbol called `PRINT_DEBUGFILE` is defined.
When that symbol is defined, the macros *print* the debugfile directives.

It is up to your build system to separately assemble each input file, and capture its output into a `.dbg` file.

> [!NOTE]
> It is both possible to concatenate everything into a single `.dbg` file, or to create one `.dbg` file per input file, and `@include` all of them in a “master“ file.
>
> The latter strategy is what's used in [gb-starter-kit].

[gb-starter-kit]: https://codeberg.org/ISSOtm/gb-starter-kit
