Undo–Redo System Using Stack (C++)

Description:
This project implements a simple Undo–Redo system using the Stack
data structure. It simulates how text editors or applications handle
undo and redo operations by maintaining two stacks.

Concept Used:
- Stack (LIFO)
- Strings
- Conditional statements
- Loops
- Functions

How It Works:
- One stack stores actions performed by the user (Undo Stack)
- Another stack stores undone actions (Redo Stack)
- When a new action is performed, redo history is cleared
- Undo operation moves the latest action from Undo Stack to Redo Stack
- Redo operation moves the latest action from Redo Stack back to Undo Stack

Features:
- Add a new action
- Undo last action
- Redo last undone action
- Display current state

Tech Stack:
- Language: C++
- Data Structures: Stack
- Tools: VS Code, GitHub

Learning Outcome:
- Strong understanding of stack operations
- Practical use of data structures
- Clear understanding of undo–redo logic used in real applications
