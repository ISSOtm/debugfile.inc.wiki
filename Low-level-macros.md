These macros give deeper abilities than the high-level ones, but they also require a deeper understanding of debugfiles.

## `dbg_var`

This defines a custom [variable].

This takes 2 arguments:

- The name of the variable, which is an identifier, used to refer to it in expressions or in the `set` action.
- The variable's default value, which is an [expression].

## `dbg_action`

This defines a custom [action]; `runtime_assert` is actually implemented using this macro, hence the similar syntax.

This takes up to 2 arguments:

- The list of [commands], which is wrapped in a RGBASM string.
- \[Optional\] A condition, which is a debugfile [expression]; it is evaluated when the **following** instruction is about to be executed, and if the result is non-zero then the action is ignored.

Note that this triggers [like `runtime_assert`](High-level-macros#When-is-it-executed), i.e. right before the instruction following this macro is executed; follow that link for examples.

## `dbg_group`

This begins an [action group], which encompasses all debugfile actions until the next `dbg_group` or `end_dbg_group`.

This takes up to 2 arguments:

- The name of the group, which is an identifier, used to refer to the group in `enable`, `disable`, and `toggle` commands.
- \[Optional\] A string, which is a human-facing name for the group.

## `end_dbg_group`

This simply ends the active group, and takes no arguments.

Note that this is not necessary to do before `dbg_group`, as starting a new group automatically ends the previous one.

[variable]: https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#var
[action]: https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#5-actions
[commands]: https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#6-commands
[action group]: https://github.com/aaaaaa123456789/gb-debugfiles/blob/master/debugfile.md#44-action-groups
[expression]: Expressions
