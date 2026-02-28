# E++ Examples & Snippets

This page contains a curated list of E++ scripts demonstrating the flexibility and clarity of the language.

---

## 🔢 Classic Algorithms

### 1. FizzBuzz
The most famous coding challenge, transformed into plain English.
```text
let number be 1.
while number is at most 20.
    if number modulo 15 equals 0.
        say "FizzBuzz".
    else if number modulo 3 equals 0.
        say "Fizz".
    else if number modulo 5 equals 0.
        say "Buzz".
    else.
        say number.
    end if.
    set number to number plus 1.
end while.
```

### 2. Recursive Factorial
A demonstration of function calling and sub-results.
```text
define factorial, accepting n.
    if n is at most 1.
        return 1.
    end if.
    let smaller be n minus 1.
    let sub result be call factorial with smaller.
    return n times sub result.
end define.

let result be call factorial with 5.
say result.
```

---

## 🏗 Pseudo-Code Implementations

### Bubble Sort
Directly translated from computer science theory.
```text
DECLARE data = list of 5, 3, 8, 4, 2.
FOR i = 0 TO 4.
    FOR j = 0 TO 3.
        IF data[j+1] < data[j] THEN
            SWAP data[j] AND data[j+1].
        ENDIF.
    NEXT.
NEXT.
PRINT data.
```

---

## 🎨 Interactive & UI Tools

### 1. Guessing Game
Combine user input, random numbers, and logic.
```text
import random.
let secret be random.randint(1, 10).
let guessed be false.

while guessed is false.
    ask "Guess a number between 1 and 10:" and store in mystery.
    if mystery == secret then.
        say "You got it!".
        set guessed to true.
    else.
        say "Try again!".
    end if.
end while.
```

### 2. Mini HTML Browser
Launch a desktop GUI from a single line of script.
```text
create window titled "Tutorial Viewer".
open url "https://google.com" in window "Tutorial Viewer".
show windows.
```

---

> **Tip:** All of these scripts can be run by saving them to a `.epp` file and executing: `epp <filename>.epp` (once E++ is installed).

[Return to Home](Home)
