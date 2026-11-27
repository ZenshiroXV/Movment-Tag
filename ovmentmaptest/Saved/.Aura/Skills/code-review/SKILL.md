---
description: "Review a Blueprint or C++ class for bugs, performance and readability, rank the findings, and fix the ones you pick."
argument-hint: "<Blueprint or C++ class>"
disable-model-invocation: true
---
If no Blueprint or class is named or selected, ask which one and stop.
Don't change anything before the user picks.

## 1. Read
- Blueprint: its components, variables, functions and graphs. C++: the header and source.
- Beyond that, only read what it directly uses.

## 2. Findings
- Up to 8, most important first, grouped as:
  - Bugs: wrong behavior or crashes
  - Performance: heavy Tick work, Get All Actors, casts or loops every frame
  - Readability: naming, oversized graphs, duplicated logic
- For each: the problem in one line, where it is, and the fix.

## 3. Fix
- Ask which to fix and stop.
- After the user picks: fix them, compile, and confirm each one.
