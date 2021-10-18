# LibString
## Common String functions

### Functions that don't modify String contents

* `str.substr$(start, [length])`  -- returns a substring of the specified string, starting from the `start`'th character. If length is not specified, the remainder is used.

* `str.find$(substr, [start_pos])` -- returns index of `substr` inside the specified string. If not found, `-1` is returned instead.

* `str.contains$(substr)` -- returns `true` if specified string contains `substr` at least once.

* `str.split$(delim_expr)` -- returns a **List** of tokens.

* `int_val.to_base$(base)` -- returns a **String** representation of the provided **Integer** **Value** converted to base `base`.

### Functions that modify String contents
* `str.erase$(start, [length])` -- erases a substring from the specified string, starting from the `start`'th character. If length is not specified, the remainder is used.

* `str.replace$(from_str, to_str, [limit])` -- replace `limit` occurrences of `from_str` with `to_str`. If limit is not specified, all occurrences will be replaced.

* `str.insert$(pos, substr)` -- insert `substr` after the `pos`'th character of the provided string.