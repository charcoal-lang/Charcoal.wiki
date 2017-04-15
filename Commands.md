There are commands for many functions useful to ASCII-art. These are listed below. Arguments are `x`, `y`, `z` and `a` respectively. Argument types in `{}` denote that multiple can be given.

### Input

**Command** | **Verbose** | **Argument types** | **Function**
---- | ---- | ---- | ----
`Ｓ` | `InputString` | `var` | Stores the next string input as a string in `x`.
`Ｎ` | `InputNumber` | `var` | Stores the next string input as a number in `x`.

### Output and Movement

**Command** | **Verbose** | **Argument types** | **Function**
---- | ---- | ---- | ----
None | `Print` | `dir str` | Prints `y` in the directions in `x`.
None | `Print` | `dir num` | Prints a line `x` characters long in the directions in `x`. The character used is automatic between `|`, `\ `, `/` and `-`.
None | `Print` | `str` | Prints `x`.
None | `Print` | `num` | Prints a line `x` characters long. The character used is automatic between `|`, `\ `, `/` and `-`.
`Ｐ` | `Multiprint` | `dir str` | Prints `y` in the directions in `x`. The cursor is not moved.
`Ｐ` | `Multiprint` | `dir num` | Prints a line `x` characters long in the directions in `x`. The character used is automatic between `|`, `\ `, `/` and `-`. The cursor is not moved.
`Ｐ` | `Multiprint` | `str` | Prints `x`. The cursor is not moved.
`Ｐ` | `Multiprint` | `num` | Prints a line `x` characters long. The character used is automatic between `|`, `\ `, `/` and `-`. The cursor is not moved.
`Ｂ` | `Box` | `num num str` | Prints a rectangle `x` characters wide, `y` characters tall, and using the first character of `z` as the border.
`ＵＯ` | `Oblong` | `num num str` | Prints a rectangle `x` characters wide, `y` characters tall, and using `z` as the fill, repeating `z` if needed.
`ＵＲ` | `Rectangle` | `num num` | Prints a rectangle `x` characters wide, `y` characters tall. The border characters are automatic between `+`, `|` and `-`.
`Ｇ` | `Polygon` | `{dir num} str` | Prints a polygon with sides in `x` with the lengths in `y` and directions, and the `z` used to fill, repeating from the origin. If the polygon cannot be closed, it will not be filled.
`Ｇ` | `Polygon` | `mdr num str` | Prints a polygon with sides in `x`, all with length `y`, and the `z` used to fill, repeating from the origin. If the polygon cannot be closed, it will not be filled.
`ＧＨ` | `PolygonHollow` | `{dir num} str` | Prints a polygon with sides in `x` with the lengths in `y` and directions, and the `z` used for the sides, repeating from the origin. Polygon is not autoclosed or filled.
`ＧＨ` | `PolygonHollow` | `mdr num str` | Prints a polygon with sides in `x`, all with length `y`, and the `z` used for the sides, repeating from the origin. Polygon is not autoclosed or filled.
`¤` | `Fill` | `str` | If the cursor is in an empty space, fills the space with `x`, repeating `x` if needed.
`ＵＢ` | `SetBackground` | `str` | Sets the background to `x`, padding if needed.
`ＵＴ` | `ToggleTrim` | | Toggles whether output is right-padded.
`⎚` | `Clear` | | Resets the canvas.
`ＵＥ` | `Extend` | `num` | Puts an `x`-cell gap between every column.
`ＵＥ` | `Extend` | `num num` | Puts an `x`-cell gap between every column, and a `y`-cell gap between every row.
`Ｍ` | `Move` | `num dir` | Move the cursor `x` characters in the direction of `y`.
`Ｍ` | `Move` | `dir` | Move the cursor one character in the direction of `x`.
`↶` | `PivotLeft` | `num` | Rotate the cursor 45 degrees counterclockwise `x` times.
`↷` | `PivotRight` | `num` | Rotate the cursor 45 degrees clockwise `x` times.
`↶` | `PivotLeft` | | Rotate the cursor 90 degrees left.
`↷` | `PivotRight` | | Rotate the cursor 90 degrees right.
`Ｊ` | `Jump` | `num num` | Jump `x` characters right, `y` characters down.

### High-level canvas operation
**Command** | **Verbose** | **Argument types** | **Function**
---- | ---- | ---- | ----
`‖` | `Reflect` | `dir` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`.
`⟲` | `Rotate` | | Rotate the canvas 90 degrees counterclockwise.
`⟲` | `Rotate` | `num` | Rotate the canvas 45 degrees counterclockwise `x` times.
`‖Ｃ` | `ReflectCopy` | `dir` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`. The original is kept and the axis is reflected.
`⟲Ｃ` | `RotateCopy` | | Rotate the canvas 90 degrees counterclockwise, with the pivot at the bottom right of the canvas. The original is kept.
`⟲Ｃ` | `RotateCopy` | `dir` | Rotate the canvas 90 degrees counterclockwise, with the pivot at the specified corner of the canvas. The original is kept.
`⟲Ｃ` | `RotateCopy` | `num` | Rotate the canvas 45 degrees counterclockwise `x` times, with the pivot at the bottom right of the canvas. The original is kept.
`⟲Ｃ` | `RotateCopy` | `dir num` | Rotate the canvas 45 degrees counterclockwise `x` times, with the pivot at the specified corner of the canvas. The original is kept.
`‖Ｔ` | `ReflectTransform` | `dir` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`. The axis is reflected and characters are flipped if possible.
`‖Ｔ` | `ReflectTransform` | `{dir}` | Reflect the canvas in each direction in `x` one at a time, the axis being perpendicular to `x`. The axis is reflected and characters are flipped if possible.
`⟲Ｔ` | `RotateTransform` | | Rotate the canvas 90 degrees counterclockwise, with the pivot at the bottom right of the canvas. Characters are rotated if possible.
`⟲Ｔ` | `RotateTransform` | `num` | Rotate the canvas 45 degrees counterclockwise `x` times, with the pivot at the bottom right of the canvas. Characters are rotated if possible.
`⟲Ｐ` | `RotatePrism` | | Rotate the canvas 90 degrees counterclockwise, with the pivot at the bottom right of the canvas. The original is kept and characters are rotated if possible.
`⟲Ｐ` | `RotatePrism` | `dir` | Rotate the canvas 90 degrees counterclockwise, with the pivot at the specified corner of the canvas. The original is kept and characters are rotated if possible.
`⟲Ｐ` | `RotatePrism` | `num` | Rotate the canvas 45 degrees counterclockwise `x` times, with the pivot at the bottom right of the canvas. The original is kept and characters are rotated if possible.
`⟲Ｐ` | `RotatePrism` | `dir num` | Rotate the canvas 45 degrees counterclockwise `x` times, with the pivot at the specified corner of the canvas. The original is kept and characters are rotated if possible.
`‖Ｍ` | `ReflectMirror` | `dir` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`. The original is kept, the axis is not reflected and characters are flipped if possible.
`‖Ｍ` | `ReflectMirror` | `{dir}` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`. The original is kept, the axis is not reflected and characters are flipped if possible.
`‖Ｏ` | `ReflectOverlap` | `dir` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`. The axis is not reflected.
`Ｃ` | `Copy` | `num num` | Copy the canvas `x` characters right and `y` characters down.

### Control flow
**Command** | **Verbose** | **Argument types** | **Function**
---- | ---- | ---- | ----
`¿` | `if` | `exp bdy bdy` | If `x` evaluates to truthy, run `y`, else run `z`.
`¿` | `if` | `exp bdy` | If `x` evaluates to truthy, run `y`.
`Ｆ` | `for` | `exp bdy` | Iterate over `x`, running `y` once per iteration. The loop variable is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`. If `x` is a number, iterate over `range(x)` instead.
`Ｗ` | `while` | `exp bdy` | Iterate while `x` is true, running `y` once per iteration. The result of `x` is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`.
`ＲＦ` | `RefreshFor` | `num exp bdy` | Iterate over `y`, running `z` and refreshing once per iteration with a minimum of `x` milliseconds timeout before the screen will be refreshed again. The loop variable is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`. If `y` is a number, iterate over `range(y)` instead.
`ＲＷ` | `RefreshWhile` | `num exp bdy` | Iterate while `y` is true, running `z` and refreshing once per iteration with a minimum of `x` milliseconds timeout before the screen will be refreshed again. The result of `y` is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`.

### Display
**Command** | **Verbose** | **Argument types** | **Function**
---- | ---- | ---- | ----
`Ｄ` | `Dump` | | Output the contents of the canvas. This has a 10 millisecond minimum interval by default.
`Ｒ` | `Refresh` | `num` | Refresh the screen with the contents of the canvas, with a minimum of `x` milliseconds timeout before the screen will be refreshed again.

### Miscellaneous
**Command** | **Verbose** | **Argument types** | **Function**
---- | ---- | ---- | ----
`Ｖ` | `Evaluate`/`eval` | `str` | Evaluates `x` as Charcoal code.
`ＵＰ` | `PythonFunction` | `str lst` | Gets the function with no return value `x` from Python, and runs it with `y` as arguments. 
`Ａ` | `Assign` | `exp var` | Assigns the result of `x` to `y`.
`⊞` | `Push` | `exp exp` | Pushes `y` to `x`.
`≡` | `switch` | `exp {exp bdy} bdy` | Depending on the value of `x`, executes `z` where `x == y` or `a` if `x` does not match any `y`.