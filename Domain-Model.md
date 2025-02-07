## 🛠️ Domain Model (Class Diagram)

This diagram represents the class structure of the **Habit Tracker** application.

### 📌 Components:
- **HabitTracker Class**: Manages the list of habits, allows adding habits, logging progress, and viewing summaries.
- **Habit Class**: Represents an individual habit with a name and count.
- **Storage Class**: Handles saving and loading of habit data.

### 🔹 Relationships:
- The **HabitTracker** class manages multiple **Habit** instances.
- The **Storage** class interacts with **HabitTracker** to save and load data.

This structure ensures the **Habit Tracker** is modular and maintainable.
