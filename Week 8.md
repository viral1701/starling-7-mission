# Week 8 — Refactor & Modules (Starling-7 Mission Console)
Beginner-friendly explanations included.  
This week teaches *how real programs are organised*—cleanly, in multiple files.

---

## ⭐ Mission Objective
The Starling-7 console is now large enough that keeping everything in one `main.py` file is messy.  
Your mission is to **split the program into separate modules** (separate `.py` files) and have `main.py` control them.

This is EXACTLY how real developers structure software.

---

## ⭐ Why this matters (simple explanation)
As programs grow:
- They become harder to read.
- Bugs become harder to find.
- Features become hard to update.
- Everything becomes tangled.

Breaking code into modules fixes this.

A **module** = a separate Python file containing related functions.  
You then use:

```python
import module_name
```

or:

```python
from module_name import function_name
```

to use that code.

---

## ⭐ New Concepts Explained

### ✅ Concept 1 — Modules (Python files)
A **module** is simply a `.py` file.

Example:
```
ship_status.py
captains_log.py
diagnostics.py
planet_explore.py
memory_core.py
```

Each one contains functions that do ONE job.

---

### ✅ Concept 2 — Imports (simple)
```python
import ship_status
```

Allows you to call:
```python
ship_status.run()
```

This is how `main.py` communicates with modules.

---

### ✅ Concept 3 — The “Single Responsibility Rule”
Every module should do **one type of job only**.

Bad:
```
ship_status.py handles ship status, logs, AND saves data
```

Good:
```
ship_status.py → ship systems
captains_log.py → logs only
memory_core.py → loading + saving only
```

This makes programs EASY to maintain and EASY to learn.

---

## ⭐ Folder Structure (You Will Create This)

```
starling7_console/
│
├── main.py
│
├── modules/
│   ├── ship_status.py
│   ├── captains_log.py
│   ├── diagnostics.py
│   ├── planet_explore.py
│   ├── memory_core.py
│   └── utils.py   (optional)
│
├── logs/
│   └── captains_log.txt
│
└── data/
    └── scores.json
```

This is a REAL software structure—professional and clean.

---

## ⭐ Step-by-Step Tasks

### **1) Create the `modules/` folder**
In VS Code Explorer:
- Right-click → **New Folder**
- Name it `modules`

---

### **2) Move your code into modules**

Example:

#### 📌 ship_status.py
```python
def run():
    print("Life Support: STABLE")
    print("Engines: IDLE")
    print("Shields: STANDBY")
```

#### 📌 captains_log.py
```python
def run():
    print("Captain’s Log system online.")
    # Add Week 3 diary logic here
```

#### 📌 diagnostics.py
```python
def run():
    print("Diagnostics running...")
    # Add Week 4 quiz logic here
```

#### 📌 planet_explore.py
```python
def run():
    print("Exploration module online.")
    # Add Week 5 adventure logic here
```

#### 📌 memory_core.py
```python
def run():
    print("Memory Core (Save/Load)")
    # Add Week 6 JSON logic here
```

---

### **3) Update `main.py` to use imports**

Example:

```python
from modules import ship_status, captains_log, diagnostics, planet_explore, memory_core

def show_menu():
    print("\n⭐ STARLING-7 CONSOLE ⭐")
    print("1) Ship Status")
    print("2) Captain's Log")
    print("3) Diagnostics")
    print("4) Exploration Module")
    print("5) Memory Core")
    print("0) Exit")
    return input("Choose: ")

while True:
    choice = show_menu()
    if choice == "1":
        ship_status.run()
    elif choice == "2":
        captains_log.run()
    elif choice == "3":
        diagnostics.run()
    elif choice == "4":
        planet_explore.run()
    elif choice == "5":
        memory_core.run()
    elif choice == "0":
        print("Shutting down...")
        break
    else:
        print("Invalid option, cadet.")
```

---

### **4) Test each module individually**
This is critical:

Run:

```
python main.py
```

Test:
- Ship Status works
- Captain’s Log works
- Diagnostics works
- Explorer works
- Memory Core works

If something doesn't work:
- You probably forgot `from modules import XYZ`.

---

## ⭐ Extensions (Optional but Highly Recommended)

### 🔹 Add a shared helper file: `utils.py`
Example:

```python
def clean_input(prompt):
    return input(prompt).strip().lower()
```

Use in other modules:

```python
from modules.utils import clean_input
```

---

### 🔹 Add colours (sticks in memory for a 13-year-old)
```python
RED = "\033[31m"
RESET = "\033[0m"
print(RED + "WARNING!" + RESET)
```

---

## ⭐ Self-Check Questions
(The student must answer these out loud or in writing)

1. Why do large programs need multiple files?  
2. What is a Python module?  
3. What does `import` actually do?  
4. What happens if two modules use the same function name?  
5. How many modules should a program have?  
6. Where should save/load code live?  

If the student can answer 1–3, they understood the week.

---

## ⭐ End-of-Week Achievement
By the end of Week 8, the learner has:

✔ Professional folder structure  
✔ Clean `main.py`  
✔ All features split into modules  
✔ Understands imports  
✔ Ready for GUI week  

They have now crossed into **real developer territory**.

---

# ⭐ WEEK 8 COMPLETE