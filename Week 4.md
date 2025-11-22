# Week 4 — Diagnostics Quiz (Lists, Dictionaries, Functions)

Welcome back, Cadet!  
This week you will upgrade the Starling-7 Diagnostics System by building a *real working quiz engine* using Python lists, dictionaries, loops, and functions.

A 13-year-old beginner should be able to follow everything here — every new syntax and concept is explained clearly.

---

# ⭐ Mission Objective

Create a **Diagnostics Quiz Module** that:
- Asks questions to the user  
- Accepts answers in different formats  
- Scores correctly  
- Shows a final mission report  
- Uses lists, dictionaries, loops, and functions  

This is your first “real” modular system — WELL DONE for getting this far.

---

# 🧠 Concepts You Will Learn

### 1. **Lists**
A list holds multiple items in order.

```python
my_list = [1, 2, 3]
```

Think of it as a drawer containing items.

---

### 2. **Dictionaries**
Dictionaries store information in **key : value pairs**.

Example:

```python
question = {
    "q": "What is 2+2?",
    "a": "4"
}
```

Keys:
- `"q"` → question text  
- `"a"` → the correct answer  

This lets you store *many* questions together in one list.

---

### 3. **List of Dictionaries**
This combines both ideas:

```python
QUESTIONS = [
    {"q": "2+2?", "a": "4"},
    {"q": "Colour of Mars?", "a": "red"}
]
```

This is a PERFECT format for quizzes because every question has its own dictionary.

---

### 4. **For Loops**
Used to go through each question:

```python
for item in QUESTIONS:
    print(item["q"])
```

---

### 5. **Functions Returning Values**

```python
def play_quiz():
    return score
```

This allows **main.py** to ask “what was the score?”  
and other modules to use that data later.

---

# 🚀 Build Tasks (Step-by-Step)

## ✅ Step 1 — Create `diagnostics.py`
Inside your `modules/` folder, create:

```
modules/diagnostics.py
```

Add the following skeleton:

```python
import random

# STEP 1: Create questions
QUESTIONS = [
    {"q": "What is 2 + 2?", "a": "4"},
    {"q": "What colour is Mars?", "a": "red"},
    {"q": "How many legs does a spider have?", "a": "8"},
    {"q": "What gas do plants breathe in?", "a": "carbon dioxide"},
]

def run():
    print("\n🛠 STARLING-7 DIAGNOSTICS MODULE 🛠")
    score = play_quiz()
    print(f"\nDiagnostics Complete. Final Score: {score}/{len(QUESTIONS)}")

# STEP 2: The quiz engine
def play_quiz():
    score = 0
    qs = QUESTIONS[:]          # Copy the list
    random.shuffle(qs)         # Shuffle to mix questions

    for item in qs:
        answer = input(item["q"] + " ").strip().lower()
        correct = item["a"].lower()

        if answer == correct:
            print("✔ Correct!")
            score += 1
        else:
            print(f"✘ Incorrect. The correct answer was: {correct}")

    return score
```

---

# 📝 Explanation of Key Code

### `QUESTIONS = [...]`
A list that stores all question dictionaries.

### `random.shuffle(qs)`
Mixes up the question order so the quiz feels more dynamic.

### `strip().lower()`
Why?

- `strip()` removes spaces around text  
- `lower()` makes everything lowercase  

This allows:

- "RED"  
- " red"  
- "Red"  

to all count as correct.

### `if answer == correct:`
Checks the correctness.

### `score += 1`
Adds one point.

### `return score`
Sends the final score back to `run()`.

---

# 🔧 Integrate With Your Console

In your `main.py` add:

```python
elif choice == "3":
    diagnostics.run()
```

(Make sure diagnostics is imported at the top.)

---

# 🌟 Extensions (Optional but Recommended)

These are important for growth. A 13-year-old can definitely learn from these.

### ⭐ Extension 1 — Accept Multiple Correct Answers
Example:

```python
{"q": "Name a primary colour", "a": ["red", "blue", "yellow"]}
```

Then checking becomes:

```python
if answer in item["a"]:
    ...
```

---

### ⭐ Extension 2 — Add Scoring Percentages

```python
percent = round((score / len(QUESTIONS)) * 100)
print(f"Success Rate: {percent}%")
```

---

### ⭐ Extension 3 — Add Difficulty Tiers
Group questions:

- Easy  
- Medium  
- Hard  

Let the user choose difficulty from the menu.

---

### ⭐ Extension 4 — Add Sound Effects (ASCII Art)
E.g.:

```
⚡ SYSTEM CHECK COMPLETE ⚡
```

---

# 🤔 Self-Check Questions

These help reinforce learning.

1. **Why do we use `.lower()` on answers?**  
2. **What’s the advantage of storing questions in dictionaries?**  
3. **Why return the score instead of printing inside the function?**  
4. **What happens if the user presses Enter without typing anything?**  
5. **Can you add your own question format? Try adding one.**

---

# 🧩 Summary

By the end of Week 4 you can:

- Use lists  
- Use dictionaries  
- Combine them  
- Build loops  
- Write functions that return values  
- Build a complete quiz engine from scratch  

This is a *massive achievement* for a 13-year-old beginner.  
You are now ready for Week 5 — **Planet Exploration Text Adventure**.