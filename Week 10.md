# Week 10 — Final Integration & Mission Report (Starling-7)

## ⭐ Overview  
This is the final week of the Starling-7 Mission Console project.  
The cadet (the student) ties everything together:  
- All modules  
- Save/load system  
- Diagnostics quiz  
- Captain’s log  
- GUI (if they built it in Week 9)  
- Charts  
- Final polish  
- Final mission report

By the end of Week 10, the Starling-7 console should feel like one connected system — not separate pieces.

---

# 🌌 1. STORY CONTEXT  
The Starling-7 is nearly restored.  
All systems are standing by.  
Only one phase remains:

**Final Systems Integration.**

The cadet must connect all modules, test all features, fix any bugs, and prepare a final mission report for Captain Vega.

---

# 🧠 2. LEARNING OBJECTIVES  
By the end of Week 10, the cadet will understand:

### ✔ How to integrate multiple Python modules  
- Importing functions from different files  
- Keeping code organised cleanly  
- Avoiding duplication or circular imports  

### ✔ How to polish and prepare a project for presentation  
- Adding comments  
- Adding instructions  
- Cleaning unused code  
- Ensuring no crashes due to bad input  

### ✔ How to “ship” a project  
- Produce a README  
- Test features with sample inputs  
- Document final behaviour  

### ✔ (Optional) Final GUI integration  
- Wiring buttons to backend functions  
- Error-safe GUI actions  

---

# 🛠 3. REQUIRED FILES (BY NOW YOU SHOULD HAVE)  
These should already exist from previous weeks:

```
starling7_console/
│
├── main.py
├── modules/
│   ├── ship_status.py
│   ├── captains_log.py
│   ├── diagnostics.py
│   ├── planet_explore.py
│   ├── memory_core.py
│   └── utils.py        (optional)
│
├── data/
│   ├── scores.json
│   └── settings.json   (optional)
│
├── logs/
│   └── captains_log.txt
│
├── charts/
│   └── progress.pdf    (Week 7)
│
└── gui/
    └── gui_app.py      (Week 9 optional)
```

If any are missing, the cadet should create them now.

---

# 🔧 4. FINAL INTEGRATION TASKS

## 🎯 TASK 1 — Clean & organise all modules  
Make sure each module has:

### ✓ A single `run()` function  
This is what `main.py` should call.

Example:

```python
def run():
    # do stuff
```

### ✓ Clear comments explaining what each function does  

Example:

```python
def run():
    """Displays ship diagnostics and returns to main menu."""
```

### ✓ No leftover debug prints  
Delete things like:

```python
print("DEBUG", something)
```

---

## 🎯 TASK 2 — Connect Save/Load to Main Console  
In Week 6, the cadet built:

- A JSON save system  
- An update system  
- A loader  

In Week 10 they must:

### **Integrate it fully into the main menu**

Example menu in `main.py`:

```
5) Save / Load Progress
```

This should call:

```python
memory_core.run()
```

---

## 🎯 TASK 3 — Add Error-Proofing (Important!)

### Add input validation to **ALL** inputs.

Example:

```python
choice = input("Choose: ").strip()

if choice not in ["0", "1", "2", "3", "4", "5"]:
    print("Invalid choice. Try again.")
    continue
```

### Add guards against missing files

```python
import os, json

if not os.path.exists("data/scores.json"):
    with open("data/scores.json", "w") as f:
        json.dump({"games":0,"history":[]}, f)
```

You MUST avoid runtime crashes.  
Beginners often miss this step.

---

## 🎯 TASK 4 — Add Final Polish

### 1. Clear top lines in main menu for readability  
```python
print("\n" * 5)
```

### 2. Add an ASCII header  
Example:

```
⭐ STARLING-7 COMMAND CONSOLE ⭐
-------------------------------
```

### 3. Make outputs friendly and readable  
Use spacing:

```
print()
print("=== Ship Status ===")
print()
```

---

## 🎯 TASK 5 — Create a Final README.md

Cadet writes this themselves.  
Include:

### Required sections:
- **Project Title**  
- **What the project does**  
- **How to run it**  
- **What each menu option does**  
- **What you learned**  
- **What you want to add next**

This is extremely important for learning real-world software engineering.

---

# 🖥 5. OPTIONAL — GUI Finalisation (Tkinter)

If the cadet built the GUI in Week 9, integrate:

### GUI Button → Calls backend function

Example:

```python
from modules import diagnostics

btn_quiz = tk.Button(root, text="Run Diagnostics", command=diagnostics.run)
```

### Add error messages using messagebox  
```python
from tkinter import messagebox
messagebox.showinfo("Saved", "Progress saved successfully.")
```

---

# 🔍 6. FINAL SELF-CHECK QUESTIONS

### ✔ Does your project run without errors from start to finish?  
Yes / No — if no, fix it.

### ✔ Does every menu option work?  

### ✔ Does every module have a `run()` function?  

### ✔ Does “Save / Load Progress” actually save AND load?  

### ✔ Does the quiz update scores.json?  

### ✔ Does the chart generate?  

### ✔ Did you comment your code for a beginner-friendly explanation?  

### ✔ Would another person be able to run this project from scratch?  

---

# 🧾 7. FINAL MISSION REPORT (The Student Writes This)

Cadet writes a summary:

### Suggested questions:
1. What did you learn across the 10 weeks?  
2. What was the hardest challenge?  
3. What are you proudest of?  
4. What would you improve if you had more time?  
5. What feature do you want to add next?  

This builds confidence and documentation skills.

---

# 🚀 8. COMPLETION BADGE  
When Week 10 is done:

```
🟦 STARLING-7 MISSION ENGINEER — LEVEL 1 COMPLETE
```

Congratulations, cadet.  
The Starling-7 is fully operational.

---
