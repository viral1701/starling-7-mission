# Week 2 — Command Console Protocols (Menus, Branching, Functions)

## ⭐ Mission Objective
You will upgrade your Starling-7 console from Week 1 so it behaves like a **real program**:
- It shows a **menu**
- The user chooses an **option**
- The program reacts using **if / elif / else**
- The menu repeats until the user selects **Exit**

This is the FIRST week where your console starts feeling like an actual system rather than a bunch of loose scripts.

---

# 🧠 Concepts Explained Clearly

### ## 1. What is a Menu?
A menu is just text printed to the screen showing options.  
The user types a number, and your program decides what to do.

Example:
```
1) Calculator  
2) Ship Status  
3) Exit
```

### ## 2. What is Branching? (if / elif / else)
Branching means:  
**“If this is true → do this, otherwise → do something else.”**

Python version:
```python
if choice == "1":
    # run calculator
elif choice == "2":
    # show ship status
else:
    # invalid option
```

### ## 3. Why Functions Matter
Functions let you group actions under a name so you can “call” them from the menu.

Example:
```python
def calculator():
    print("Calculator running…")
```

You avoid copy-paste and keep code clean.

### ## 4. What is a Loop?
A loop repeats code.  
A menu must repeat until you choose exit.

Typical loop:
```python
while True:
    # show the menu forever until break
```

---

# 🛠️ Build Tasks (Step-by-Step)

## ✓ Task 1 — Create the Menu Text

In `main.py` add:

```python
def show_menu():
    print("\n⭐ STARLING-7 MAIN CONSOLE ⭐")
    print("1) Calculator")
    print("2) Ship Status")
    print("0) Exit")
    return input("Select an option: ")
```

### Explanation  
- The menu prints each time the function runs  
- `return input()` sends the chosen option back to the main loop  

---

## ✓ Task 2 — Create Your First Loop

Below the function:

```python
while True:
    choice = show_menu()

    if choice == "1":
        print("Running calculator...")
    elif choice == "2":
        print("Showing ship status...")
    elif choice == "0":
        print("Shutting down console…")
        break
    else:
        print("Invalid choice. Try again.")
```

### Explanation  
- `while True:` = loop forever  
- `break` = escape/leave the loop  
- Each block only runs if its condition matches  

---

## ✓ Task 3 — Move Week 1 Code into Functions

### Example:

```python
def calculator():
    try:
        a = float(input("First number: "))
        b = float(input("Second number: "))
        print("Sum:", a + b)
        print("Product:", a * b)
    except ValueError:
        print("❌ That wasn't a number.")
```

Then update menu:

```python
if choice == "1":
    calculator()
```

---

## ✓ Task 4 — Add a Second Working Feature

Choose from:
- A mood check  
- System greeting  
- Random compliment  
- Simple status screen for the ship  

### Example: Ship Status

```python
def ship_status():
    print("Life Support: STABLE")
    print("Engines: IDLE")
    print("Shields: STANDBY")
```

Then activate it with:

```python
elif choice == "2":
    ship_status()
```

---

# 💡 Extensions (Optional Challenges)

- Add input validation:
```python
if choice not in ["0", "1", "2"]:
```

- Make a “clear screen” effect:
```python
print("\n" * 40)
```

- Add a random compliment:
```python
import random
compliments = ["You got this!", "Great job cadet!", "Starling-7 is proud!"]
print(random.choice(compliments))
```

---

# 🧪 Self-Check Questions

1. What does a loop do for your menu?  
2. Why is it useful to move code into functions?  
3. What happens if you forget `break` on Exit?  
4. Why do menus return strings instead of numbers?  
5. How do you handle an invalid menu choice?

---

# 📦 Week 2 Output Checklist

You should now have:
- A looping menu  
- Two working features  
- Functions for calculator + another feature  
- An exit option  
- Basic error handling  

---

# ⭐ End of Week 2
Great job.  
Your Starling-7 console now behaves like a real program that responds to user choices!

Next week (Week 3), you’ll build the **Captain’s Log System** using file writing and reading.