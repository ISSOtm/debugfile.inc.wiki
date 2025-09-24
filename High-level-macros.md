These macros form the higher-level functionality of `debugfile.inc`; this means that little to no knowledge about debugfiles is required to use them.

## `runtime_assert`

The flagship macro: check that something is true at runtime, and halt emulation if it's not.

It takes up to 2 arguments:

- An [expression], which if it evaluates to 0, causes a message to be printed in the emulator's console and emulation to be halted.
- \[Optional\] A [string], which forms the message that is printed if the assertion fails.

> [!NOTE]
> [Debugfile expressions] are not entirely like RGBASM expressions!
> Please follow that link for further information.

### When is it executed?

`runtime_assert` is bound to execution of the next byte emitted; it may help to think of this macro like an instruction.
It triggers *right before* that byte is executed.

```asm
call Foo
runtime_assert a != 0, "Foo returned zero?!"
call Bar
```

This assert would trip before `Bar` is called.
(But the `pc` register would still be pointing at the first byte of the `call Bar` instruction.)

<table><thead><tr><th>Probably not what you want:</th><th>Better:</th></tr></thead><tbody><tr><td>

```asm
Foo:
	; ...
	ret
	runtime_assert a != 0, "Foo should never return zero"
```

</td><td>

```asm
Foo:
	; ...
	runtime_assert a != 0, "Foo should never return zero"
	ret
```

</td></tr></tbody></table>

> [!TIP]
> I recommend placing your `runtime_assert`s as early as possible, as this generally means less reverse-stepping to get to the cause of the issue.

## `unreachable`

A specialised analog of `runtime_assert`, which *always* triggers.

It takes one argument, a [string] that will be displayed if the **following** instruction/data is ever (about to be) executed.

```asm
	jr z, .zero
	jr nz, .nonzero
	unreachable "How did we get here?"
	ret
```

## `dbg_log`

This acts similarly to `runtime_assert`, but prints its [string] to the emulator's console without pausing emulation.

For example, [fortISSimO] uses it to (optionally) [print the rows being read](https://codeberg.org/ISSOtm/fortISSimO/blob/744e2fd3f88083a45c4e9afca37c23c696cf1dbc/fortISSimO.asm#L376).

It takes up to 2 arguments:

- A [string], which will be printed right before the **following** instruction is executed.
- \[Optional\] An [expression] which, if it evaluates to 0 when the instruction is executed, prevents the log from being emitted.

```asm
.loop
	dbg_log "Looping wih b == \{b\}"
	call .loopBody
	dec b
	dbg_log "We will loop again", @b > 0
	jr nz, .loop
```

[string]: Strings
[expression]: Expressions
[fortISSimO]: https://codeberg.org/ISSOtm/fortISSimO
