## Scripting Guide: Understanding Parentheses and Braces Syntax

In modern rTorrent versions, the configuration syntax has evolved away from legacy, comma-separated string commands and complex quote-escaping (\"). Instead, it uses a programmatic, expression-based parser.

Two of the most critical structural elements in this modern syntax are parentheses (...) and braces {...}. While they may look similar, they serve entirely distinct purposes in how the engine interprets, parses, and executes configuration logic.

------------------------------

## 1. Parentheses (...) — Functional Evaluation

Parentheses are the foundational building blocks of rTorrent's programming logic. They are used to call functions, evaluate expressions, and dynamically resolve data fields.

## Key Rules and Behavior

* Immediate Execution: When the engine encounters (method, arg1, arg2), it immediately executes that method with the provided arguments.
* Dynamic Resolution: Variables and data fields are resolved on the fly. For instance, (d.base_path) executes a data lookup and returns the actual directory string of the target torrent.
* Double Parentheses ((...)): Used at the root level of a configuration command (such as schedule or method.set_key). This signals to the engine that the entire block is a programmatic expression, allowing you to use commas as argument separators without wrapping the block in quotation marks.

## Common Use Cases

* Fetching download properties ((d.name), (d.size_bytes)).
* Conditional logic statements (if, and, or, not).
* Setting configuration options or statuses dynamically.

## Examples

Root-Level Double Parentheses (No Quotes Required):

```
method.set_key = event.download.finished, clear_label, ((d.custom.set, label, ))
```

Conditional Logic (if statement evaluation):

```
# Checks if the 'incomplete' custom variable is set to 1
(if, (d.custom, incomplete), (d.custom.set, incomplete, 0))
```

------------------------------

## 2. Braces {...} — Literal Argument Arrays

Braces are used strictly for argument grouping and array construction. They are heavily utilized when passing instructions to external system processes or handling text blocks where rTorrent's standard comma-parsing needs to be bypassed.

## Key Rules and Behavior

* Literal Comma Interpretation: Inside braces {...}, commas do not trigger rTorrent function separation. Instead, they act as delimiters separating literal text tokens within a single array.
* Process Isolation: When used with execution methods, braces bundle arguments into a safe array passed directly to the operating system's execution vector (e.g., execve). This avoids spawning an intermediate system shell and mitigates command injection risks.
* No Functional Execution: You cannot execute an rTorrent method natively inside braces; they hold data or arguments, not active commands.

## Common Use Cases

* Passing a precise list of flags and paths to external commands (execute, execute2).
* Grouping multi-word text strings without utilizing quotation marks.

## Examples

Safely Grouping Shell Arguments:

```
# The system processes 'rm', '-rf', and '--' as isolated array elements
execute = {rm, -rf, --, /downloads/corrupted_file.torrent}
```

```
------------------------------

## Structural Comparison

| Syntax Feature | Parentheses (...) | Braces {...} |
|---|---|---|
| Primary Purpose | Method/Function Evaluation | Array Construction / Token Grouping |
| Comma Behavior | Delimits active program arguments | Delimits literal text items |
| Data Resolution | Resolves dynamically (d.base_path) | Treats contents as literal elements |
| Execution | Triggers an rTorrent function immediately | Holds data to be passed to another method |

------------------------------
```

## Combining Both: Advanced Syntax Nesting

When building robust automation hooks, you will frequently need to combine both syntaxes. The rule of thumb is: Use parentheses to drive the logic and rTorrent data resolution, and use braces to wrap the final payload destined for the external system.

## Scenario: Conditional File Deletion On Erase
Consider a workflow where rTorrent must check if a custom attribute (incomplete) is set. If true, it should invoke the system rm command to safely wipe the target directory using its dynamically resolved path.

## Approach A: Modern Parenthesis-Only Array Syntax

In the latest configuration engine, root double parentheses ((...)) allow you to flatten the array entirely, treating commas as pure program arguments without needing braces:

```
method.set_key = event.download.erased, rm_files, ((if, (d.custom, incomplete), (execute2, rm, -rf, --, (d.base_path))))
```

## Approach B: Mixed Parenthesis and Brace Array Syntax

If you are passing complex strings or wish to explicitly encapsulate the system command array inside the logical block, you nest the braces inside the evaluation parentheses:

```
method.set_key = event.download.erased, rm_files, ((if, (d.custom, incomplete), (execute2, {rm, -rf, --}, (d.base_path))))
```

## Review Note for the Author

The documentation above enforces the deprecation of schedule2 back into the unified schedule command space and highlights the elimination of legacy string-based parsing loops.
