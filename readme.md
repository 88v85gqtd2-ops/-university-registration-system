# Interactive University Registration System

## 📌 Project Description
This is a terminal-based University Registration System built using Python and Object-Oriented Programming (OOP).  
It simulates a real university portal where students can view courses, register, and calculate tuition fees.

---

## 🚀 Features
- View available courses (Lectures & Labs)
- Register courses by ID
- View student schedule
- Calculate and print tuition bill
- Handles invalid input safely (error handling)

---

## 🧠 OOP Concepts Used

### 1. Abstraction
Used an abstract class Course to define a blueprint for all courses.

### 2. Inheritance
Created two classes:
- PracticalLab
- TheoreticalLecture  
Both inherit from Course.

### 3. Encapsulation
Protected important data like:
- credit hours
- capacity  
using private variables (`__credit_hours`, `__capacity`)

### 4. Polymorphism
Each course type has its own implementation of:
- calculate_tuition()

---

## ▶️ How to Run

```bash
python main.py