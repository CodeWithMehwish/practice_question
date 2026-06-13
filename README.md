# C++ OOP Practice Programs

This repository contains three C++ Object-Oriented Programming practice programs demonstrating key OOP concepts such as classes, inheritance, operator overloading, static members, and matrix operations.

---

## 📌 1. AdvancedNumber (Class Inheritance & Operator Overloading)

### Description:
This program demonstrates single inheritance and operator overloading.

- A base class `Number` stores an integer value.
- A derived class `AdvancedNumber` inherits from `Number`.
- The `+` operator is overloaded to add two objects.
- The result is displayed using a member function.

### Concepts Used:
- Class inheritance
- Operator overloading
- Encapsulation

---

## 📌 2. Complex Number (Static Member & Operator Overloading)

### Description:
This program works with complex numbers and tracks object creation using a static variable.

- Stores real and imaginary parts.
- Uses a static variable `count` to track total objects created.
- Overloads `+` operator for complex number addition.
- Demonstrates behavior of temporary objects and constructors.

### Concepts Used:
- Static data members
- Constructors (default & parameterized)
- Operator overloading
- Object lifecycle tracking

---

## 📌 3. Matrix Addition (Operator Overloading)

### Description:
This program performs matrix addition using operator overloading.

- Takes input for two matrices.
- Uses a 2D array to store values.
- Overloads `+` operator for element-wise matrix addition.
- Displays input and result matrices.

### Concepts Used:
- 2D arrays
- Operator overloading
- Class design
- Input/output handling

---

## 🚀 How to Run

```bash
g++ filename.cpp -o output
./output