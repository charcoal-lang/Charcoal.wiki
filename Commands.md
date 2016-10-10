There are commands for many functions useful to ASCII-art. These are listed below. Arguments are listed in angle brackets (`<>`).

### Output and Movement

**Command** | **Function**
---- | ----
`<x : String>` | Prints `x`.
`<x : Number>` | Prints a line `x` characters long. The character used is automatic between `|`, `` \ ``, `/` and `-`.
`Ｐ<x : Directions><y : String>` | Prints `y` in the directions in `x`. The cursor is not moved.
`Ｐ<x : Directions><y : Number>` | Prints a line `x` characters long in the directions in `x`. The character used is automatic between `|`, `` \ ``, `/` and `-`. The cursor is not moved.
`Ｐ<x : String>` | Prints `x`. The cursor is not moved.
`Ｐ<x : Number>` | Prints a line `x` characters long. The character used is automatic between `|`, `` \ ``, `/` and `-`. The cursor is not moved.
`Ｂ<x : Number><y : Number><z : String>` | Prints a rectangle `x` characters wide, `y` characters tall, and using the first character of `z` as the border.
`Ｒ<x : Number><y : Number>` | Prints a rectangle `x` characters wide, `y` characters tall. The border characters are automatic between `+`, `|` and `-`.
`Ｇ{<x : Direction><y : Number>}<z : String>` | Prints a polygon with sides in `x` with the lengths in `y` and directions, and the `z` used to fill, repeating from the origin. If the polygon cannot be closed, it will not be filled.
`Ｇ<x : Directions><y : Number><z : String>` | Prints a polygon with sides in `x`, all with length `y`, and the `z` used to fill, repeating from the origin. If the polygon cannot be closed, it will not be filled.
`Ｍ<x : Number><y : Direction>` | Move `x` characters in the direction of `y`.
`Ｍ<x : Direction>` | Move one character in the direction of `y`.
`↶<x : Number>` | Rotate the cursor 45 degrees counterclockwise `x` times.
`↷<x : Number>` | Rotate the cursor 45 degrees clockwise `x` times.
`↶` | Rotate the cursor 90 degrees left.
`↷` | Rotate the cursor 90 degrees right.
`Ｊ<x : Number><y : Number>` | Jump `x` characters right, `y` characters down.

### High-level canvas operation
**Command** | **Function**
---- | ----
`‖<x : Direction>` | Reflect the canvas in direction `x`.
`⟲<x : Number>` | Rotate the canvas 45 degrees counterclockwise `x` times.
`‖Ｃ<x : Direction>` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`, and half a character beyond the furthest character in that direction.
`‖Ｏ<x : Direction>` | Reflect the canvas in direction `x`, the axis being perpendicular to `x`, and on the furthest character in that direction.
`Ｃ<x : Number><y : Number>` | Copy the canvas `x` characters right and `y` characters down.

### Control flow
**Command** | **Function**
---- | ----
`Ｆ<x : Variable><y : Body>` | Iterate over `x`, running `y` once per iteration. The loop variable is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`. If `x` is a number, iterate over `range(x)` instead.
`Ｗ<x : Expression><y : Body>` | Iterate while `x` is true, running `y` once per iteration. The result of `x` is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`.
`ＨＦ<x : Number><y : Variable><z : Body>` | Iterate over `y`, running `z` and refreshing once per iteration with a minimum of `x` milliseconds timeout before the screen will be refreshed again. The loop variable is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`. If `y` is a number, iterate over `range(y)` instead.
`ＨＷ<x : Number><y : Expression><z : Body>` | Iterate while `y` is true, running `z` and refreshing once per iteration with a minimum of `x` milliseconds timeout before the screen will be refreshed again. The result of `y` is stored in the first free variable in `ικλμνξπρςστυφχψωαβγδεζηθ`.

### Display
**Command** | **Function**
---- | ----
`Ｄ` | Output the contents of the canvas. This has a 10 millisecond minimum interval by default.
`Ｒ<x : Number>` | Refresh the screen with the contents of the canvas, with a minimum of `x` milliseconds timeout before the screen will be refreshed again.