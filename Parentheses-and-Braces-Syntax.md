# Scripting: Parentheses and Braces Syntax


Configuration commands use parentheses `(...)` and braces `{...}` to bypass string wrapper parsing, eliminating outer quotation marks and backslash escaping.


## At a Glance

* **`(...)`** instantiates an internal `torrent::Object` with a function flag for runtime evaluation and command execution.
* **`((...))`** escapes the function object when passing it directly as an argument to commands like `method.set_key`, `schedule`, and event triggers.
* **`{...}`** constructs a list object.
* **`{(...)}`** wraps and escapes embedded function objects so you do not need to individually double-quote or double-parenthesize each nested function block.


## 1. Parentheses `(...)` — Functional Evaluation


### Behavior

* Automatically generates a key/args dictionary structure (`torrent::Object`).
* Resolves method strings and tracks down variables on the fly.
* Directs sequential logic via conditional keywords (`branch`, `if`).


### Detailed Explanation

The configuration engine evaluates everything inside a single parenthesis block `(cmd, ...)` as a dynamic instruction. Instead of interpreting the contents as raw text strings, rTorrent flags the block internally as an executable unit. 

When configuring hooks or automated tasks, you often need to pass functions as arguments to other commands (like `method.set_key` or `schedule`). Writing these loops as double parentheses `((...))` escapes the inner function block. This signals to the root parser that the commas belong to the argument list of the nested function, rather than splitting the parent command prematurely. This mechanism is the preferred and clean way to pass functional logic without wrapping text in quotation marks.


### Examples

```ini
# Depth-2 double parentheses escape the method, bypassing outer quotes entirely
method.set_key = event.download.finished, clear_label, ((d.custom.set, label, ""))

# Expression checks status and falls back to true condition
(if, (d.custom, incomplete), (d.custom.set, incomplete, 0))
```


## 2. Braces `{...}` — List Objects and Advanced Escaping


### Behavior

* **`{...}`** builds a native list object containing literal strings or distinct argument tokens.
* **`{(...)}`** acts as a structural wrapper that escapes embedded function blocks, preventing the parser from breaking up inner function commas.


### Detailed Explanation

Braces are strictly used for grouping items into a list object. Inside a basic brace vector `{item1, item2}`, commas do not trigger rTorrent functions; they serve as list element dividers. This is primarily used to isolate command flags sent straight to the operating system execution vector.

Combining braces and parentheses into the **`{(...)}`** syntax provides an elegant alternative for handling complex event bindings. Wrapping your logical conditions and actions inside a brace-escaped block allows you to nest multiple standard function objects freely. This structure guarantees that rTorrent treats the entire expression as a contained sequence of executable actions, completely eliminating the need to double-quote or double-parenthesize every single inner function object manually.


## Structural Comparison

| Feature | Parentheses `(...)` | Braces `{...}` |
| :--- | :--- | :--- |
| **Parser Type** | `torrent::Object` (with Function Flag) | List Object Vector |
| **Comma Action** | Splits program method arguments | Splits list object tokens |
| **Evaluation** | Evaluates and updates data dynamically | Treats contents as raw literal values |


## Syntax Evolution: Old Style vs. New Style


### Old Style (Legacy String & Quote Escaping)

The legacy configuration relies heavily on string wrapper passing. This forces nested arguments into multiple layers of outer quotation marks and escaped inner quotes (`\"`), which are error-prone and harder to parse:

```ini
schedule = foo, 0, 10, "load.start=~/Download/watch_old/*.torrent,\"d.custom.set=incomplete,1\""
method.set_key=event.download.finished, cldvar,"branch=d.custom=incomplete,\"d.custom.set=incomplete,0\""
method.set_key=event.download.erased, rm_files,"branch=d.custom=incomplete,\"execute={rm,-rf,--,\$d.base_path=}\""
method.set_key=event.download.erased, rm_torrent_files,"branch=d.custom=incomplete,d.delete_tied="
```


### New Style (Pure Parenthesis Tree / Escaped Functions)

The preferred, modern alternative drops all quotation marks entirely. By leveraging parenthetical evaluation arrays, function blocks are safely escaped as deep arguments. Note that variables must also be cleanly escaped as functional blocks (e.g., `((d.base_path))`) inside the deepest execution layers:

```ini
schedule = foo, 0, 10, ((load.start, ~/Download/watch_old/*.torrent, ((d.custom.set, incomplete, 1)) ))
method.set_key = event.download.finished, cldvar, ((branch, ((d.custom, incomplete)), ((d.custom.set, incomplete, 0)) ))
method.set_key = event.download.erased, rm_files, ((branch, ((d.custom, incomplete)), ((execute, rm, -rf, --, ((d.base_path)) )) ))
method.set_key = event.download.erased, rm_torrent_files, ((branch, ((d.custom, incomplete)), ((d.delete_tied)) ))
```


### Preferred Approach: Function List Containment `{(...)}`

Instead of handling complex multi-layered parenthesis escapes for inner commands and paths, you can pass the logic block as a **list containing a function**. This acts as a robust literal shield, completely removing the need to escape the deepest arguments or variables (allowing you to use a flat `(d.base_path)` call cleanly):

```ini
# Passes the block as a list-wrapped function, preventing argument parsing issues inside the shell command
method.set_key = event.download.erased, rm_files, {(branch, ((d.custom, incomplete)), ((execute, rm, -rf, --, (d.base_path) )) )}
```
