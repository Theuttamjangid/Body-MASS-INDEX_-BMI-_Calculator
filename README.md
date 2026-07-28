# 🏋️ BMI Calculator in Python

A simple Python project that calculates the **Body Mass Index (BMI)** using a user's weight and height. This project is beginner-friendly and demonstrates the use of Python input, arithmetic operations, and conditional statements.

---

## 📌 Features

- Accepts weight in **kilograms (kg)**
- Accepts height in **inches**
- Calculates BMI using the standard BMI formula
- Displays the user's BMI
- Classifies BMI into different health categories

---

## 🧮 BMI Formula

Since the weight is entered in **kilograms** and the height is entered in **inches**, the program first converts the height to meters.

### Formula

```
Height (meters) = Height (inches) × 0.0254

BMI = Weight (kg) / (Height (meters)²)
```

---

## 💻 Python Code

```python
weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in inches: "))

height = height * 0.0254

BMI = weight / (height * height)

print("Your BMI is:", round(BMI, 2))

if BMI < 18.5:
    print("Category: Underweight")
elif BMI < 25:
    print("Category: Normal weight")
elif BMI < 30:
    print("Category: Overweight")
else:
    print("Category: Obese")
```

---

## ▶️ How to Run

1. Install Python (3.x)
2. Clone this repository

```bash
git clone https://github.com/your-username/bmi-calculator-python.git
```

3. Navigate to the project folder

```bash
cd bmi-calculator-python
```

4. Run the program

```bash
python bmi.py
```

---

## 📷 Sample Output

```
Enter your weight in kg: 70
Enter your height in inches: 68

Your BMI is: 23.46
Category: Normal weight
```

---

## 📊 BMI Categories

| BMI Range | Category |
|-----------|----------|
| Below 18.5 | Underweight |
| 18.5 – 24.9 | Normal Weight |
| 25.0 – 29.9 | Overweight |
| 30.0 and Above | Obese |

---

## 📂 Project Structure

```
BMI-Calculator/
│
├── bmi.py
├── README.md
└── LICENSE (optional)
```

---

## 🎯 Learning Objectives

This project helps beginners understand:

- Python Variables
- User Input
- Data Types
- Arithmetic Operations
- Conditional Statements (`if`, `elif`, `else`)
- Mathematical Calculations
- Code Organization

---

## 🚀 Future Improvements

- Add a graphical user interface (GUI) using Tkinter
- Accept height in feet & inches
- Accept metric and imperial units
- Save BMI history
- Plot BMI trends using Matplotlib
- Input validation for incorrect values

---

## 🛠️ Technologies Used

- Python 3
- VS Code / PyCharm
- Command Line Terminal

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project helpful, please consider giving it a **⭐ Star** on GitHub.

Happy Coding! 🚀
