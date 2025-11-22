# Week 7 — Mission Progress Charts (matplotlib)

## ⭐ Mission Objective
This week you learn how to **turn your saved scores into real charts**, just like a data scientist.  
Your goal:  
- Load your quiz score history from `scores.json`.  
- Create a chart using **matplotlib**.  
- Save it as a PDF into `charts/progress.pdf`.

This is a big step: you’re moving from “making programs” to **visualising data**.

---

# 🧠 Key Concepts (Explained Simply)

### 📌 What is matplotlib?
- A Python library for **drawing charts**.
- You don’t need any fancy features.  
- ONE rule from your instructions:  
  **Only 1 chart per figure** and **don’t manually set colours**.

### 📌 What is a line chart?
- A set of points connected with lines.  
- Perfect for showing progress over time (your quiz scores).

### 📌 What is a bar chart?
- Bars instead of lines.  
- Good for comparing individual results (e.g., last 5 scores).

---

# 🛠️ STEP-BY-STEP EXPLANATION

## 1️⃣ Ensure the folder exists
Create this folder:
```
starling7_console/
    charts/
```
Python cannot save a chart if the folder doesn’t exist.

---

## 2️⃣ Load your history from JSON

Your `scores.json` should contain something like:
```json
{
  "games": 4,
  "history": [3, 4, 2, 5]
}
```

In Python, load the file like this:

```python
import json

with open("data/scores.json", "r") as f:
    data = json.load(f)

history = data.get("history", [])
```

### Explanation:
- `json.load(f)` loads the JSON file into a Python dictionary.  
- `data.get("history", [])` safely gets the list of scores.

---

## 3️⃣ Handle empty data
A beginner mistake is forgetting this:

If you have **zero scores**, matplotlib will crash or plot nothing.

So add:

```python
if not history:
    print("No mission data yet. Complete a quiz first!")
    return
```

---

## 4️⃣ Create your first line chart

```python
import matplotlib.pyplot as plt

plt.plot(history)
plt.title("Starling-7 Mission Progress")
plt.xlabel("Mission Number")
plt.ylabel("Score")
plt.savefig("charts/progress.pdf")
plt.close()
```

### Explanation of each line:
- `plt.plot(history)` → draws a simple line chart  
- `title()` → adds a chart title  
- `xlabel()` and `ylabel()` → help label the axes  
- `savefig()` → saves it into a PDF  
- `close()` → closes the figure so memory doesn’t leak

---

## 5️⃣ Add optional bar chart for last 5 scores

```python
recent = history[-5:]

plt.bar(range(len(recent)), recent)
plt.title("Recent Mission Performance (Last 5)")
plt.savefig("charts/recent_progress.pdf")
plt.close()
```

### Explanation:
- `history[-5:]` → slices last 5 entries  
- `plt.bar()` → draws bars  
- We again call `savefig()` to save to a file.

---

# 📂 Suggested File Structure After Week 7

```
starling7_console/
    main.py
    modules/
        diagnostics.py
        ...
    data/
        scores.json
    charts/
        progress.pdf
        recent_progress.pdf   (optional)
```

---

# 🧪 Your Week 7 Tasks

### ✅ **Required**
1. Load the `scores.json` file.  
2. Create `charts/progress.pdf` from the full score history.  
3. Use ONE matplotlib chart per figure.  
4. Do NOT add colours manually (only default allowed).  

### ⭐ **Optional Extensions**
- Add the “last 5 missions” bar chart.  
- Add a message in the UI:  
  `"Mission progress chart generated successfully."`  
- Create a chart showing **average score over time**.  

---

# 📝 Self-Check (Very Important)
Answer these aloud or write them down:

1. What happens if `history` is empty?  
2. Why do we call `plt.close()` after saving a figure?  
3. How would you add labels to each point of the line chart?  
4. What is the difference between a line chart and a bar chart?  

---

# 🎯 End of Week Summary
By the end of Week 7 you should be able to:

- Read JSON data  
- Work with lists  
- Use matplotlib  
- Generate and save charts  
- Handle empty data safely  

This is real-world data engineering work — congratulations cadet.  