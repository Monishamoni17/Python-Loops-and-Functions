# 🐍 PYTHON LOOPS & FUNCTIONS

While Loop (Number Guessing Game) | For Loop (Multiplication Table) | Functions (BMI Calculator)

## 📌 1. Project Overview

This project focuses on fundamental Python programming concepts through three practical exercises. Each program demonstrates a different approach to iteration, decision-making, and code reusability.

### 🎯 Objectives

- 🔄 Practise iteration using `while` and `for` loops.
- 🎮 Apply `break`, `continue`, and `else` to control program flow.
- ✖️ Generate multiplication tables using `range()`.
- ⚖️ Define and use functions with parameters and return values.

### 🛠️ Tools & Technologies

| Tool / Technology | Application |
|:---|:---|
| 🐍 Python 3 | Core programming language |
| 📓 Google Colab | Notebook development and execution |
| 🎲 `random` module | Random number generation |

---

## 📚 2. Project Modules

| 🎲 Module | 💻 Implementation | 🔑 Key Concepts |
|:---|:---|:---|
| 01 – Number Guessing Game | `while` loop | `break`, `continue`, `else`, conditional logic |
| 02 – Multiplication Table | `for` loop | `range()`, iteration, arithmetic |
| 03 – BMI Calculator | User-defined function | Parameters, `return`, formatted output |

## 🧰 3. Technical Skills Demonstrated

| Skill Area | Concepts / Methods |
|:---|:---|
| 🔹 Input Handling | `input()`, `int()`, `float()` |
| 🔹 Conditional Logic | `if`, `elif`, `else` |
| 🔹 Iteration | `while`, `for`, `range()` |
| 🔹 Flow Control | `break`, `continue`, loop `else` |
| 🔹 Function Development | `calculate_bmi(weight, height)` |
| 🔹 Output Formatting | f-strings, `:.2f` |

---

# 🎲 4. Task 01 – Number Guessing Game

<sub>🟦 CONCEPT: WHILE LOOP & CONTROL STATEMENTS</sub>

### 💡 Objective

Create a number guessing game in which the player has **3 attempts** to identify a randomly generated number between **1 and 10**.

An out-of-range guess does not consume an attempt.

### 🔄 Program Flow

```mermaid
flowchart TD
    A["🎲 Generate random number"] --> B{"Attempts remaining?"}
    B -- Yes --> C["Enter a guess"]
    C --> D{"Between 1 and 10?"}
    D -- No --> B
    D -- Yes --> E{"Correct guess?"}
    E -- No --> F["Too high / Too low"]
    F --> B
    E -- Yes --> G["🎉 Congratulations!"]
    B -- No --> H["Better luck next time!"]

    style A fill:#DBEAFE,stroke:#2563EB,color:#111827
    style C fill:#FEF3C7,stroke:#D97706,color:#111827
    style G fill:#DCFCE7,stroke:#16A34A,color:#111827
    style H fill:#FEE2E2,stroke:#DC2626,color:#111827
```

### 💻 Python Implementation

```python
import random

secret_number = random.randint(1, 10)
attempts = 3

while attempts > 0:
    guess = int(input("Guess the number (between 1 and 10): "))

    if guess < 1 or guess > 10:
        print("Your guess is out of range. Please guess between 1 and 10.")
        continue

    attempts = attempts - 1

    if guess == secret_number:
        print("Congratulations! You guessed the correct number.")
        break
    elif guess > secret_number:
        print("Too high. Try again.")
    else:
        print("Too low. Try again.")
else:
    print("Better luck next time!")
```

### 🖥️ Sample Output

```text
Guess the number (between 1 and 10): 5
Too low. Try again.
Guess the number (between 1 and 10): 7
Congratulations! You guessed the correct number.
```

### 🔍 Concepts Applied

- 🔁 **`while`** – Repeats the game while attempts remain.
- ⏭️ **`continue`** – Skips the remaining statements when the guess is outside the valid range.
- 🛑 **`break`** – Terminates the loop when the correct number is guessed.
- 🔄 **`else`** – Executes when the loop completes without a `break`.

---

# ✖️ 5. Task 02 – Multiplication Table Generator

<sub>🟩 CONCEPT: FOR LOOP & RANGE()</sub>

### 💡 Objective

Generate a multiplication table from **1 to 10** for a number entered by the user.

### 💻 Python Implementation

```python
number = int(input("Enter the number for which you want the multiplication table: "))

for i in range(1, 11):
    result = number * i
    print(number, "x", i, "=", result)
```

### 🖥️ Sample Output

```text
Enter the number for which you want the multiplication table: 9
9 x 1 = 9
9 x 2 = 18
9 x 3 = 27
9 x 4 = 36
9 x 5 = 45
9 x 6 = 54
9 x 7 = 63
9 x 8 = 72
9 x 9 = 81
9 x 10 = 90
```

### 🔍 Concepts Applied

- 🔁 **`for`** – Executes the calculation for each value in the sequence.
- 🔢 **`range(1, 11)`** – Generates values from 1 to 10; the stop value 11 is excluded.
- 🧮 **Arithmetic operation** – Calculates the product during each iteration.

> 💡 **Quick Tip:** `range(1, 11)` stops before 11, so it generates numbers from 1 to 10.

---

# ⚖️ 6. Task 03 – BMI Calculator

<sub>🟪 CONCEPT: USER-DEFINED FUNCTIONS & PARAMETERS</sub>

### 💡 Objective

Calculate Body Mass Index (BMI) using the user's weight in kilograms and height in metres through a reusable Python function.

### 📐 BMI Formula

\[
BMI = \frac{Weight\ (kg)}{Height\ (m)^2}
\]

### 💻 Python Implementation

```python
def calculate_bmi(weight, height):
    bmi = weight / (height ** 2)
    return bmi

weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters: "))

result = calculate_bmi(weight, height)
print(f"Your BMI is: {result:.2f}")
```

### 🖥️ Sample Output

```text
Enter your weight in kg: 48
Enter your height in meters: 1.55
Your BMI is: 19.98
```

### 🔍 Concepts Applied

- 📝 **Function Definition** – `def` creates the reusable `calculate_bmi()` function.
- 📥 **Parameters** – `weight` and `height` are passed to the function.
- 📤 **Return Value** – `return` sends the calculated BMI to the calling code.
- 🎯 **Output Formatting** – `:.2f` displays the result to two decimal places.

---

## 🐞 7. Challenges Faced & Learning Outcomes

| ⚠️ Challenge Encountered | 💡 What I Learned |
|:---|:---|
| The multiplication table displayed only `5 x 10 = 50`. | The `print()` statement must be indented inside the loop to execute during every iteration. |
| Height was initially entered in centimetres. | The BMI formula requires height in metres; for example, 154 cm should be entered as `1.54`. |

---

## 🧠 8. Key Takeaways

- ✅ `break` terminates a loop, while `continue` moves execution to the next iteration.
- ✅ A loop's `else` block runs when the loop finishes without encountering `break`.
- ✅ A `for` loop is suitable when the number of iterations is known.
- ✅ A `while` loop is suitable when repetition depends on a condition.
- ✅ Functions improve code reusability, structure, and readability.

---

## 📁 9. Repository Structure

```text
📦 Python-Loops-and-Functions
│
├── 📓 Python_Loops_and_Functions.ipynb
│       └── Google Colab Notebook
│
└── 📄 README.md
        └── Project Documentation
```

| File | Description |
|:---|:---|
| 📓 `Python_Loops_and_Functions.ipynb` | Google Colab notebook containing the assignment programs |
| 📄 `README.md` | Project documentation |

---

## 👩‍💻 10. About Me

### **Monisha**
🎯 Aspiring Data Analyst

**💻 Skills & Learning Journey**

📊 Excel | 🗄️ SQL | 📈 Power BI | 🐍 Python

*Building analytical and technical skills through consistent practice and project-based learning.*

---

### 🌟 One Concept at a Time. One Project at a Time.
⭐ If you find this project helpful, feel free to star the repository!

</div>
