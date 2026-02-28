# E++ Language Official Guide

Welcome to the **Language Guide**. This page explains the core syntax and philosophy behind E++.

---

## 🏛 Philosophy

E++ is built on the idea that logic should be as accessible as a written recipe. By removing math symbols and cryptic punctuation, E++ allows anyone with a basic grasp of English to write and understand instructions. It is designed to be a **"Literal Instruction Language"**.

---

## 📜 Core Rules

Every line of E++ code must end with a **period (.)**.  
Commas (`,`) are ignored by the parser and can be used for natural readability.

### 1. Variables and Assignment
Variables are declared using phrases like `let` and `be`.
- **Declaration:** `let age be 25.` or `let age = 25.`
- **Reassignment:** `set age to age plus 1.` or `set age = age + 1.`
- **Input Storage:** `ask "Name?" and store it in user name.`

### 2. Math & Logic
Standard programming symbols are supported, but English words are preferred for clarity:
- **Math:** `plus` (+), `minus` (-), `times` (*), `divided by` (/)
- **Logic:** `and` (&&), `or` (||), `not` (!)
- **Comparisons:** `equals` (==), `is` (==), `is greater than` (>), `is less than` (<)

### 3. Control Flow
Blocks start with `if`, `else if`, or `else`, and must end with `end if`.
```text
if score is at least 90.
    say "Grade: A".
else if score is at least 80.
    say "Grade: B".
else.
    say "Keep trying!".
end if.
```

### 4. Loops
- **Condition-based:** `while [condition]. ... end while.`
- **Count-based:** `repeat [number] times. ... end repeat.`
- **Iterative:** `for each [item] in [list]. ... end for.`

### 5. Collection Handling
E++ simplifies dynamic list management:
- **Creation:** `let inventory be a new list.`
- **Operations:** `add "sword" to inventory.` / `remove "shield" from inventory.`
- **Access:** `say item 1 of inventory.` / `say size of inventory.`

### 6. Functions (Modular Logic)
Define reusable blocks of code:
```text
define greeting, accepting name.
    say "Hello, " plus name.
end define.

call greeting with "Alice".
```

### 7. Global Records (Objects)
Create entities with properties easily:
```text
set person to record.
    set person name to "Alice".
    set person age to 30.
end record.
```

---
[Return to Home](Home)
