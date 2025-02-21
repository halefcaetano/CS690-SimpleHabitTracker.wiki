# 🛠️ Domain Model (Class Diagram)  

This diagram represents the **class structure** of the Habit Tracker application. It defines how different entities interact within the system.

---

## 📌 Components  

- **User Class** – Represents a user of the application.  
- **Habit Class** – Represents an individual habit being tracked.  
- **Tracker Class** – Manages the habit tracking data, including progress logs.  
- **Progress Log Class** – Records individual habit completion over time.  

---

## 🔹 Relationships  

- **A User can have multiple Habits** (**1-to-Many** → `User 1 → * Habit`).  
- **Each Habit belongs to a Tracker**, which manages logs (**1-to-Many** → `Tracker 1 → * Habit`).  
- **A Habit can have multiple Progress Logs** (**1-to-Many** → `Habit 1 → * ProgressLog`).  

---

## 📷 **Domain Model Diagram:**  
![Domain Model](https://github.com/halefcaetano/CS690-SimpleHabitTracker/blob/main/1image.png?raw=true)
