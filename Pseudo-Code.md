# E++ Pseudo-Code Support Guide

E++ is uniquely positioned as a powerful, runnable pseudo-code engine. This feature makes it effortless to translate blackboard algorithms directly into executable programs.

---

## 🏗 Why Use Pseudo-code in E++?
- **Textbook Friendly:** Keywords match those found in university textbooks and standardized tests.
- **Runnable Documentation:** Your algorithm is both human-readable documentation AND the source code.
- **Mixed Mode:** You can mix standard E++ English syntax and pseudo-code in the same file.

## 📜 Key Pseudo-code Constructs

### 1. Variables & Assignment
Declare variables with type hints or simple initialization:
```text
DECLARE x = 10.
DECLARE name = "Alice".
DECLARE count AS INTEGER.
DECLARE greeting AS STRING.
DECLARE items AS ARRAY.
DECLARE flag AS BOOLEAN.

ASSIGN score = 100.
high score <- 500.
```

### 2. Standard Input/Output
Direct methods for communication:
```text
PRINT "Total results:".
OUTPUT result.
DISPLAY "Execution finished.".

INPUT user input.
READ user name.
INPUT age WITH PROMPT "What is your age?".
```

### 3. Loop Structures
E++ supports all traditional loop types:
- **FOR TO:** `FOR i = 1 TO 10. ... NEXT.`
- **STEP:** `FOR i = 0 TO 100 STEP 10. ... NEXT.`
- **WHILE DO:** `WHILE x > 0 DO. ... ENDWHILE.`
- **DO UNTIL (Do-While):** `DO. ... UNTIL x > 10.`
- **LOOP WHILE:** `DO. ... LOOP WHILE x < 100.`

### 4. Switch Case
Avoid deep `IF/ELSE` chains with elegant switch logic:
```text
SWITCH grade
    CASE "A"
        PRINT "Excellent!".
    CASE "B"
        PRINT "Good".
    DEFAULT
        PRINT "Try harder".
ENDSWITCH.
```

### 5. Utility Commands
Specialized commands common in algorithmic writing:
- **SWAP:** `SWAP a AND b.` (Atomic swap of two values)
- **MODIFIERS:** `INCREMENT item.` / `DECREMENT score BY 10.`
- **BLOCKS:** `BEGIN ... END.` (Optional semantic block markers)

---

> **Tip:** All pseudo-code keywords (e.g., `DECLARE`, `PRINT`, `SWITCH`) are case-insensitive, but writing them in `UPPERCASE` is a common convention to differentiate them from identifiers.

[Return to Home](Home)
