# ⭐ Starling-7 Mission Training — Week 1  
## **Bring the Ship Online (Beginner Python Basics)**  
**Audience:** 13-year-old, complete beginner  
**Theme:** You are a trainee engineer waking up on a space vessel, Starling-7.  
**Week Goal:** Learn how to run Python, make it print text, get user input, do basic maths, and handle errors.

---

# 🚀 1. What You Will Learn This Week
This week teaches the absolute foundations of programming:

### ✔ `print()`  
Shows text on the screen.  
Example:  
```python
print("Hello, Cadet!")
```

### ✔ `input()`  
Lets the user type something.  
Example:  
```python
name = input("What is your name? ")
```

### ✔ Numbers: `int()` and `float()`  
Turns text into numbers.  
Example:  
```python
age = int(input("How old are you? "))
distance = float(input("Distance to planet? "))
```

### ✔ `try:` / `except:`  
Stops the program crashing if something goes wrong.  
Example:  
```python
try:
    value = int(input("Enter a number: "))
except ValueError:
    print("That wasn't a number!")
```

---

# 🔧 2. Setting Up Python & VS Code (Windows)

### ✅ Step 1 — Install Python  
1. Go to **https://python.org**  
2. Click **Downloads → Python 3.x for Windows**  
3. RUN the installer  
4. IMPORTANT: **tick the box**:  
   **✓ Add python.exe to PATH**  
5. Finish installation.

### Test Python  
Open **Command Prompt** (search: *cmd*), then type:

```
python --version
```

Or if that fails:

```
py --version
```

Use whichever one works (`python` or `py`).

---

### ✅ Step 2 — Install VS Code  
1. Download from **https://code.visualstudio.com**  
2. Install  
3. Open VS Code  
4. Press **Ctrl + Shift + X**  
5. Search for and install:
   - **Python**
   - **Pylance**
   - **Black Formatter**

---

### ✅ Step 3 — Create Project Folder  
Create a new folder on Desktop:

```
C:\Users\<YOU>\Desktop\starling7_console
```

Open it in VS Code:  
**File → Open Folder…**

Inside VS Code:
- Right-click in Explorer → “New File” → name it: `main.py`

---

# 🚀 3. This Week’s Mission: Bring Starling-7 Online

## ⭐ Part 1 — Show the boot message
Your first task is to make the ship appear like it's starting up.

Create a file:  

`main.py`

Add this:

```python
print("⭐ Starling-7 Boot Sequence Activated ⭐")
print("Initialising core systems...")
```

Run it:

```
python main.py
```

or

```
py main.py
```

You just created your first Python program.  
Congratulations, Cadet. 🎉

---

# ⭐ Part 2 — Ask for the Cadet's Name

Add:

```python
name = input("Cadet, identify yourself: ")
print("Welcome aboard, Cadet " + name + ".")
```

### ✔ Explanation  
- `input()` waits for the user to type  
- It returns a **string** (text)  
- You can join strings using `+`

---

# ⭐ Part 3 — Build the Mini Calculator

Ask for **two numbers** and add them.

```python
try:
    a = float(input("Enter first number: "))
    b = float(input("Enter second number: "))

    print("Sum:", a + b)
    print("Product:", a * b)

except ValueError:
    print("⚠ Error: You didn't enter a number.")
```

### ✔ Explanation  
- `float()` converts text → number  
- If the user types letters, `float()` fails  
- `try:` catches errors so the program doesn’t crash  
- `print("Sum:", a + b)` shows the addition result  

---

# ⭐ Part 4 — Put All Week 1 Code Together

Your full **Week 1** version of `main.py` could look like:

```python
print("⭐ Starling-7 Boot Sequence Activated ⭐")
print("Initialising core systems...")

name = input("Cadet, identify yourself: ")
print("Welcome aboard, Cadet " + name + ".")

print("\n--- Mini Calculator ---")

try:
    a = float(input("Enter first number: "))
    b = float(input("Enter second number: "))

    print("Sum:", a + b)
    print("Product:", a * b)

except ValueError:
    print("⚠ Error: You didn't enter a number.")
```

---

# 🚀 4. Extensions (Optional Extra Challenges)

### ⭐ Easy  
- Add subtraction  
- Add division  
- Display results using f-strings:
  ```python
  print(f"The sum is {a + b}")
  ```

### ⭐ Medium  
- Add a fake loading bar:
  ```python
  print("Loading...")
  print("█░░░░░")
  print("██░░░░")
  print("██████")
  ```

### ⭐ Hard  
- Only accept numbers and loop until they type a valid one  
- Add a “reboot system” command

---

# 🧠 5. Self-Check (Make Sure You Understand)

Answer these aloud or write them down:

1. What does `print()` do?  
2. What type of data does `input()` return?  
3. What is the difference between `int` and `float`?  
4. Why do we use `try` / `except`?  
5. What happens if a user enters letters instead of a number?

If you can answer these, you are ready for **WEEK 2**.

---

# 🎉 End of Week 1  
Amazing work, Cadet.  
Starling-7 is online thanks to you.

Proceed to **Week 2** when ready.