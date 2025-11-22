# Week 6 — Memory Core (JSON Save & Load System)

## ⭐ Mission Objective
You will give the Starling-7 console the ability to **save** and **load** data.  
This means your program will **remember things** even after it is closed — just like a real game save system.

You will use **JSON**, a very common data format used by games, apps, and websites.

---

# 🚀 Why Week 6 Matters
Until now, everything your program did existed only while it was running.  
When the program ended → **all information was forgotten**.

From Week 6 onward, your Starling-7 console can:

- Store quiz scores
- Store adventure outcomes
- Track player performance
- Keep logs and counters
- Load saved progress next time

This is a big step into **real software engineering**.

---

# 🧠 What is JSON?

### JSON = JavaScript Object Notation  
A simple way to store data in a **text file** using:

- `{ }` → objects/dictionaries  
- `[ ]` → lists  
- `"key": value` → pairs  

It looks like Python dictionaries, but **keys must be in quotes**.

### Example:
```json
{
  "games": 3,
  "history": [4, 5, 3]
}
```

This is **NOT Python** — it's a **text format** that many languages understand.

---

# 🧰 Python Tools You Must Know This Week

### 1. `import json`
Loads the JSON module.

### 2. `json.dump(data, file)`
Saves Python → JSON file.

### 3. `json.load(file)`
Loads JSON file → Python.

### 4. `try` / `except`
Protects your code from bad or missing files.

---

# 🛠 Step-by-Step Build Tasks (Full Beginner Explanation)

## ✅ **Step 1 — Create the data folder**

Inside your project:

```
starling7_console/
    data/
        scores.json
```

If the folder doesn't exist, create it manually.

---

## ✅ **Step 2 — Create a scores.json file**

Inside `data/scores.json` write:

```json
{
  "games": 0,
  "history": []
}
```

### What these mean:

| Key | Meaning |
|-----|---------|
| `games` | how many diagnostic quizzes have been played |
| `history` | list of past scores (one integer per game) |

---

## ✅ **Step 3 — Loading JSON at startup**

Create a module:

```
modules/memory_core.py
```

Paste this and study the explanation under it:

```python
import json
import os

SAVE_PATH = "data/scores.json"

def load_scores():
    """Load JSON safely. If file missing or broken, return default data."""
    if not os.path.exists(SAVE_PATH):
        return {"games": 0, "history": []}

    try:
        with open(SAVE_PATH, "r") as f:
            return json.load(f)
    except json.JSONDecodeError:
        # File exists but is corrupted or edited incorrectly
        return {"games": 0, "history": []}
```

### Explanation of the code:
- `os.path.exists()` checks if the file exists.
- `json.load()` reads the JSON file and converts it to a Python dict.
- `JSONDecodeError` catches broken JSON formatting.

---

## ✅ **Step 4 — Saving data after each quiz**

Still in `memory_core.py`, add:

```python
def save_scores(data):
    """Save the dictionary to JSON in a human-readable format."""
    with open(SAVE_PATH, "w") as f:
        json.dump(data, f, indent=4)
```

### Explanation:
- `"w"` → write mode (overwrites)
- `json.dump` → Python → JSON
- `indent=4` → makes the file nicely formatted

---

## ✅ **Step 5 — Connect JSON to your Quiz (Week 4)**

Open:

```
modules/diagnostics.py
```

After calculating a score, add:

```python
from modules.memory_core import load_scores, save_scores

def run():
    print("Diagnostics Running...")

    score = run_quiz()   # ❗ This is your Week 4 quiz code

    data = load_scores()
    data["games"] += 1
    data["history"].append(score)
    save_scores(data)

    print("Score saved to Memory Core.")
```

---

# 🔍 Why This Works

### When quiz ends:
- Load old data  
- Increase game counter  
- Append new score  
- Save everything back  

### Next time you start the console:
It will **remember every past quiz score**.

---

# 🧪 Testing Your Memory Core

Try running your quiz 3 times:

After each run, open:

```
data/scores.json
```

You should see:

```json
{
    "games": 3,
    "history": [5, 3, 4]
}
```

If you get:

- empty file  
- numbers missing  
- weird characters  

Then your JSON is broken → use the default handling in `load_scores()`.

---

# ⚡ Extensions (Optional but Recommended)

### ⭐ Extension 1 — Track Best Score
```
data["best"] = max(data["history"])
```

### ⭐ Extension 2 — Track Average Score
```python
data["average"] = sum(data["history"]) / len(data["history"])
```

### ⭐ Extension 3 — Track timestamps
Use:

```python
import datetime
datetime.datetime.now().isoformat()
```

Add inside `history` objects.

---

# 🎯 Self-Check (Answer These)

1. What is JSON and why do we use it?  
2. What happens if the JSON file is corrupted?  
3. Why does Python need `"w"` mode when saving?  
4. Why must JSON keys be inside quotes?  
5. What’s the difference between `json.dump()` and `json.load()`?

---

# 🏁 End of Week 6
Your Starling-7 console now has **true long-term memory**.  
This is a major step toward real software engineering.

Next week: **Charts!**