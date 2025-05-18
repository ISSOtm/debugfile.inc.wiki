Strings in debugfiles function much like strings everywhere else: opened with a quote, closed with another quote.
But they have a few other features that are very useful!

## Expressions

It is possible to print the result of an [expression] inside of a string, by putting an [expression] between braces.
You can also append a comma and some digits + a character to change how the value will be formatted; if you are familiar with C format (`printf`), they'll be familiar.
See [this table](https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#73-expression-escape-sequences) for a list of format codes.

Here is an example: `runtime_assert [@hl] == 0, "Wrong actor command ${[@hl],02$}!"`... which could print `Wrong actor command $2A!`.

## Special characters

Debugfiles don't use the typical escape sequences like `\t` or `\"`; instead, they are written `{:t}` and `{:q}` respectively.
See [this table](https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#75-character-replacement-escape-sequences) for a list of supported escape sequences.

[expression]: Expressions
