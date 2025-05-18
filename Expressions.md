`debugfile.inc` passes most of its expressions directly to the generated debugfile; since the expressions are evaluated by the emulator, a different set of functionality is available than typical RGBDS expressions.
[The debugfile specification][expressions] has exhaustive information, but is not necessarily easy to read; this page aims to provide a gentler introduction.

## Variables and symbols

Debugfile expressions have access to runtime information, such as the CPU's registers; this information is passed via **variables**.
Variables can be written like symbols (e.g. `hl`), or they can be prefixed by an at-sign (e.g. `@hl`).
The latter form is only required if there is a symbol with the same name as the variable, but is otherwise identical to the first form.

There is one variable for each of the CPU registers (both 8-bit and 16-bit), one for each of the four flags (`zf`, `cf`, and so on).
There are other variables, [as listed in this table][variables]; they are however less occasionally useful.

## Operators

Most operators are the same as RGBASM's; however, a couple differences are noteworthy:

- Function calls (`STARTOF()`, for example) are not available.
- `BANK()` is replaced by the (unary) `&&` operator; for example, write `&&SomeData` instead of `BANK(SomeData)`.
- The closest equivalent to `BANK(@)` is the (unary) `&` operator; it returns the **active** bank *at that address*.
  The address isn't particularly important, it serves to tell the emulator whether we're looking for the current ROM, VRAM, SRAM, or WRAM bank.

  For example: `&(SomeData + 42)`.
  In particular, to easily check if a certain symbol's bank is the active one: `runtime_assert &SomeData == &&SomeData` (checking if the active ROM/VRAM/SRAM/WRAM bank number is equal to that which `SomeData` belongs to); this works even if `SomeData` does not belong to a banked area, because then both sides of the `==` operator will evaluate to 0.
- The `**` operator does NOT perform exponentiation; instead, it returns the upper half of the 64-bit product of its operands.
  For example, since $2fff8 x $27ffd8 = $77fe480140 mathematically, `$2fff8 * $27ffd8` returns `$fe480140`, whereas `$2fff8 ** $27ffd8` returns `$77`.

Refer to [this section of the spec][operators] for further information.

### Memory accesses

One particularly noteworthy operator is the memory access, written `[<address>]` like with RGBASM instructions.
There are however several interesting details:

- **Access size**: the closing bracket can be suffixed with one or two characters to access two or four bytes of memory respectively; use `!` for little-endian, or `?` for big-endian.
  So, for example, `[@hl!]` is equivalent to `[@hl] | [@hl + 1] << 8`.
- **Accessibility override**: By default, the memory access is performed as if by the CPU; this includes VRAM being locked out by the PPU, for example.
  If you want to get the value that's *actually* there regardless, add a `^` before the `]` (and after the access size symbol, if there is one).
- **Bank**: By default, the active bank at `<address>` will be read, unless `<address>` begins with a symbol (then that symbol's bank is read).
  You can specify a bank explicitly by writing `[<bank>:<address>]`, or discard a symbols's bank information by writing `[:<address>]` (e.g. `[:SomeData + 69]`).

[expressions]: https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#53-expressions
[variables]: https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#variables
[operators]: https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#operators
