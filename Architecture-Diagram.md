![Architecture Diagram](https://github.com/user-attachments/assets/01aab515-82e7-4ea2-a41e-36a0ec057192)

## 🛠️ Architecture Diagram

This diagram represents the overall system architecture of the **Habit Tracker** application.

### 📌 Components:
- **User**: The external entity that interacts with the system.
- **Console Application**: Handles user input, displays menus, and outputs data.
- **Habit Tracker Module**: Processes user actions (add habit, log progress, view summary).
- **Storage System**: Stores and retrieves habit data (JSON file or database).

### 🔹 Connections:
- The **User** interacts with the **Console Application**.
- The **Console Application** communicates with the **Habit Tracker Module**.
- The **Habit Tracker Module** interacts with the **Storage System** to save and retrieve habit data.

This structure ensures the **Habit Tracker** is modular, scalable, and maintains data persistence.
