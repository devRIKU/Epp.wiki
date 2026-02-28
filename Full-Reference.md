# E++ Full Reference Guide

This is the comprehensive list of every keyword, built-in, and feature supported by the E++ language.

---

## 1. Variables and Assignment
- `let [var] be [val].` / `let [var] = [val].` (Standard assignment)
- `set [var] to [val].` / `set [var] = [val].` (Reassignment)
- `let [var] be a new list.` (Empty list creation)
- `set [var] to record. ... end record.` (Entity initialization)
- `set [var] to text block. ... end text.` (Multi-line strings)

## 2. Expressions and Math
Standard symbols: `+`, `-`, `*`, `/`, `>`, `<`, `>=`, `<=`, `==`, `!=`, `=`, `and`, `or`, `not`.

English equivalents (can be mixed):
- `plus` / `minus` / `times` / `divided by` / `modulo`
- `is greater than` / `is less than` / `is at least` / `is at most` / `equals` / `is` / `is not`

## 3. Collections (Lists)
- `list of [val], [val2].` (Inline population)
- `add [val] to [list].` (Append to tail)
- `remove [val] from [list].` (Remove match)
- `item [index] of [list].` (1-indexed access)
- `size of [list].` (Current length)
- `call sort list [list]` / `call reverse list [list]` (Utility functions)

## 4. Input and Output
- `say [val].` / `display [val].` (Standard output to terminal)
- `ask [prompt] and store in [var].` (Synchronous terminal input)
- `write [content] to file [name].` (Local disk IO)
- `read file [name] into [var].` (Local disk IO)

## 5. Control Flow
- `if [cond] then. ... else if [cond] then. ... else. ... end if.`
- `while [cond] do. ... end while.`
- `repeat [count] times. ... end repeat.`
- `for each [item] in [list]. ... end for.`
- `stop loop` / `skip loop` (Equivalent to `break` and `continue`)

## 6. Logic Protection
- `try. ... on error. ... end try.` (Exception management)
- `attempt. ... if it fails. ... end attempt.` (Alternate phrasing)

## 7. Functions
- `define [name], accepting [args]. ... end define.` (Classic format)
- `define [name], with [args]. ... give back [val]. ... end define.` (Extended format)
- `call [name] with [args].` (Function invocation)

## 8. Pseudo-Code Specifics
- `DECLARE [var] = [val]` / `DECLARE [var] AS [type]`
- `ASSIGN [val] TO [var]` / `[var] <- [val]`
- `PRINT [val]` / `OUTPUT [val]` / `DISPLAY [val]`
- `FOR [var] = [start] TO [end] STEP [step]. ... NEXT.`
- `SWITCH [var]. ... CASE [val]. ... DEFAULT. ... ENDSWITCH.`
- `SWAP [var1] AND [var2]` (Atomic swap)
- `INCREMENT [var] BY [n]` / `DECREMENT [var]`

---
[Return to Home](Home)
