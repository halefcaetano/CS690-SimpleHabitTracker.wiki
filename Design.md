![image2](https://github.com/user-attachments/assets/6359f8a4-6b19-4d28-b587-9be1798a2bd0)

## 🛠️ Class Diagram (Domain Model)

This diagram represents the main classes and their relationships in the **Habit Tracker** system.

### 📌 Components:
- **HabitTracker Class**: Manages the list of habits, allows adding habits, logging progress, and viewing summaries.
- **Habit Class**: Represents an individual habit with a name and count.
- **Storage Class**: Handles saving and loading of habit data.

### 🔹 Relationships:
- The **HabitTracker** class manages multiple **Habit** instances.
- The **Storage** class interacts with **HabitTracker** to save and load data.

This structure ensures **modularity and easy maintenance** for the application.
