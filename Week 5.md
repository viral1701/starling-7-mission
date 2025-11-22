# **Week 5 — Planet Exploration Text Adventure (FULL LESSON)**  
*A beginner-friendly Python lesson with clear explanations, no jargon confusion, and lots of examples.*

---

# 🌍 **Mission Theme**
You’re now an **Explorer Cadet** for the Starling-7 crew.  
The ship has landed on a new planet, and you must program a **text adventure** that allows the player to explore rooms, collect items, and make decisions that change the outcome.

This project teaches **state**, **inventory**, **branching logic**, and **dictionaries** — all core beginner programming concepts.

---

# 🎯 **Week 5 Learning Objectives (Explained Simply)**

### ✔ Understand what **state** means  
"State" is just a word programmers use to describe **what is true right now** in the program.  
Examples of state:
- Does the player have a key?
- Which room are they in?
- Did they visit the cave already?

Your code needs to keep track of this.

---

### ✔ Use **lists** to store inventory  
A list stores multiple things:

```python
inventory = []
inventory.append("key")
```

Now `"key"` is stored inside the list.

---

### ✔ Create **rooms** using dictionaries  
A dictionary is a data structure that stores **labels → values**.

Example:

```python
landing_zone = {
    "description": "A silent open plain with glowing blue grass.",
    "options": ["north", "east"]
}
```

This describes what the room *is* and *what choices are possible*.

---

### ✔ Use **branching** (`if`, `elif`, `else`) for choices  
This lets the player choose actions:

```python
choice = input("Go left or right? ")

if choice == "left":
    print("You found a hidden cave!")
```

---

### ✔ Return **True** or **False** at the end  
Your adventure should return:
- `True` if the player wins  
- `False` if they lose

This helps other parts of your program know what happened.

---

# 🚀 **What You Will Build**
A **three-room text adventure** where:
- The player can move through rooms.
- Certain choices require items from the inventory.
- The game has **at least one winning path** and **one losing path**.

You’ll place everything inside:
```
modules/planet_explore.py
```

---

# 🧠 **Step-by-Step Tutorial**

---

# ⭐ Step 1: Create the Inventory

In Python, a list can grow and shrink.  
Start with:

```python
inventory = []
```

Whenever the player picks up an item:

```python
inventory.append("crystal")
```

Whenever you need to check if the player has it:

```python
if "crystal" in inventory:
    print("Your crystal glows brightly...")
```

---

# ⭐ Step 2: Define Your Rooms

Rooms are dictionaries holding:
- A description
- What choices the player can make

Example:

```python
landing_zone = {
    "description": "You land on a glowing plain. There is a path north and a cave to the east.",
    "north": "crystal_canyon",
    "east": "dark_cave"
}
```

Another room:

```python
crystal_canyon = {
    "description": "A canyon filled with floating crystals. A deep hum vibrates.",
    "south": "landing_zone",
    "item": "crystal"
}
```

A dangerous room:

```python
dark_cave = {
    "description": "A pitch-black cave. Something is moving inside...",
    "requires": "crystal",     # You can add conditions!
    "forward": "ancient_ruins"
}
```

You don’t need these exact names — but use the structure.

---

# ⭐ Step 3: Make the Adventure Loop

You want the game to keep running until:
- The player wins (return True)
- The player dies/loses (return False)

Basic loop structure:

```python
current_room = "landing_zone"

while True:
    # show room description
    # ask what the player wants to do
    # update state
```

You will fill this in soon.

---

# ⭐ Step 4: Handling Player Choices

Example:

```python
choice = input("Where do you go? ").strip().lower()

if choice == "north":
    current_room = "crystal_canyon"
elif choice == "east":
    current_room = "dark_cave"
else:
    print("Invalid direction.")
```

---

# ⭐ Step 5: Item Pickup

Whenever the room has an `"item"` field:

```python
if "item" in room and room["item"] not in inventory:
    print(f"You found a {room['item']}!")
    inventory.append(room["item"])
```

---

# ⭐ Step 6: Winning and Losing

Example:

```python
if current_room == "ancient_ruins":
    print("You unlocked the star relic. You win!")
    return True
```

Losing:

```python
if current_room == "dark_cave" and "crystal" not in inventory:
    print("A creature attacks in the darkness. Mission failed!")
    return False
```

---

# 🧪 **FULL Example (Beginner-Friendly)**
Put this inside:

```
modules/planet_explore.py
```

```python
def run():
    inventory = []
    rooms = {
        "landing_zone": {
            "description": "You land on a glowing plain. Paths lead north and east.",
            "north": "crystal_canyon",
            "east": "dark_cave"
        },
        "crystal_canyon": {
            "description": "A canyon full of floating crystals. One falls into your hands.",
            "south": "landing_zone",
            "item": "crystal"
        },
        "dark_cave": {
            "description": "A dark cave. You hear breathing. Forward lies ancient ruins.",
            "forward": "ancient_ruins",
            "requires": "crystal"
        },
        "ancient_ruins": {
            "description": "The ruins glow. A relic sits in the center.",
            "win": True
        }
    }

    current = "landing_zone"

    print("🌍 Planet Exploration Begins!")

    while True:
        room = rooms[current]
        print("\n" + room["description"])

        # Item pickup
        if "item" in room and room["item"] not in inventory:
            inventory.append(room["item"])
            print(f"You picked up a {room['item']}!")

        # Winning room
        if "win" in room:
            print("🏆 You retrieved the relic — Mission Success!")
            return True

        # Losing check
        if "requires" in room:
            if room["requires"] not in inventory:
                print("❌ Something attacks you in the darkness... Mission Failed.")
                return False

        # Show options
        moves = [k for k in room.keys() if k not in ("description", "item", "requires", "win")]
        print("Possible paths:", ", ".join(moves))

        direction = input("Where do you go? ").strip().lower()

        if direction in room:
            current = room[direction]
        else:
            print("Invalid choice.")
```

---

# ⭐ **Extensions (Optional)**

### 🔧 Add health points  
Create `health = 5` and subtract when entering dangerous rooms.

### 💬 Add NPCs  
Let a robot speak to the player using `print()` messages.

### 🌀 Add a map  
Show ASCII art like:

```
 [Canyon]
    |
 [Landing] — [Cave]
```

### 🔀 Branching endings  
Add more winning outcomes:
- Rescue ending  
- Escape ending  
- Hidden treasure ending  

---

# 📝 **Self-Check Questions**

1. What is "state" in programming?  
2. Why is an inventory list useful?  
3. How is a dictionary different from a list?  
4. What happens if you try to enter a room without the required item?  
5. Why does the game need a final `return True` or `return False`?

---

# 🎉 **Week 5 Complete!**
Next week you’ll learn to **save player progress using JSON** so the game can remember your adventures.