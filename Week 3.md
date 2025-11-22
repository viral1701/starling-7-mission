# Week 3 — Captain’s Log System (Files)  
*Starling-7 Mission Training Workbook – Week 3*

---

## 🚀 Mission Objective  
You will add a **Captain’s Log System** to the Starling-7 console.  
This lets the user **write log entries** and **read the last few logs**, similar to a diary.

This week introduces a *fundamental programming power*:  
**Storing information permanently using files**, so that the data is still there the next time the program runs.

By the end of Week 3, your console will be able to:
- Save diary/log entries into a text file  
- Load and show previous entries  
- Prevent losing data when the program stops  

---

# 📘 What You’ll Learn (Explained Simply)

## 🗂️ 1. What is a File in Programming?
A **file** is information saved on the computer:
- Notes  
- Scores  
- Game progress  
- A diary/log  

When you stop the program, **variables disappear**,  
but **files stay** — making them perfect for saving progress.

---

## ✏️ 2. Writing to a File
This saves text *at the end* of a file:

```python
with open("logs/captains_log.txt", "a", encoding="utf-8") as file:
    file.write("Hello Space!\n")
```

### Why this works:
- `"logs/captains_log.txt"` → the file’s location  
- `"a"` → **append mode**, which means “add to the end”  
- `with` → safely opens and closes the file  
- `.write()` → writes text  
- `"\\n"` → newline (pressing Enter)

---

## 📖 3. Reading from a File
To read the file line-by-line:

```python
with open("logs/captains_log.txt", "r", encoding="utf-8") as file:
    lines = file.readlines()
```

- `"r"` → **read mode**  
- `.readlines()` → returns a **list of strings**, one per line  

Example output list:

```python
["Stardate 001: System online\n", "Stardate 002: Found alien artifact\n"]
```

---

## 🔁 4. Lists (Review from Week 2)
You can slice a list to get the last 5 entries:

```python
last_five = lines[-5:]
```

This means:
- `-1` → last  
- `-2` → second last  
- `-5:` → last five entries  

---

# 🛠️ Build Tasks (Step-by-Step)

## 🧩 **1. Create a `logs/` folder**
In VS Code:
- Right-click your project folder  
- Choose **New Folder**  
- Name it: `logs`  

Inside it create a file:
```
captains_log.txt
```
Leave it empty for now.

---

## 🧩 **2. Add “Write Log” option in your menu**

Example menu addition:

```python
print("2) Captain's Log")
```

When selected, the program should:
1. Ask the user for a log message  
2. Append it to the file  
3. Confirm it was saved  

**Starter logic:**

```python
def write_log():
    entry = input("Write your log entry: ").strip()
    if entry:
        with open("logs/captains_log.txt", "a", encoding="utf-8") as file:
            file.write(entry + "\n")
        print("Log saved!")
    else:
        print("Empty log not saved.")
```

---

## 🧩 **3. Add “Read Log” option**

This should load the last 5 entries.

```python
def read_logs():
    try:
        with open("logs/captains_log.txt", "r", encoding="utf-8") as file:
            lines = file.readlines()

        if not lines:
            print("No logs yet.")
            return

        print("\nLast 5 Entries:")
        for line in lines[-5:]:
            print("- " + line.strip())

    except FileNotFoundError:
        print("Log file missing. Create a new one in /logs/")
```

---

# 🎮 Week 3 Feature Requirements

Your Captain’s Log module must:
- Let the user write a message  
- Save it to `logs/captains_log.txt`  
- Show the last 5 logs  
- Handle missing/empty files  
- Prevent blank log entries  

---

# ⭐ Extensions (Optional but Recommended)

These build real programming skill:

### 🔹 1. Add timestamps
Use `datetime`:

```python
from datetime import datetime
timestamp = datetime.now().strftime("[%Y-%m-%d %H:%M]")
file.write(timestamp + " " + entry + "\n")
```

### 🔹 2. Number each entry  
Add a counter that auto-increments.

### 🔹 3. Delete last entry  
Harder challenge:
- load lines  
- pop the last one  
- rewrite the file  

### 🔹 4. Search logs by keyword  
Use `if keyword in line.lower():`

---

# 🧠 Self-Check (Prove You Understand)

1. What file mode do you use to **append** text?  
2. Why is `.strip()` useful for log entries?  
3. What happens if you try to read from a file that doesn’t exist?  
4. What is the difference between writing `"a"` and `"w"`?  
5. Why do you need `"\\n"` when writing logs?  
6. Can you explain what a *list slice* is?

If you can answer these, you’ve mastered Week 3.

---

# 🚀 End of Week 3  
You’ve now unlocked **persistent data**, one of the most important skills in all of programming.

The Captain’s Log is now a permanent part of Starling-7.