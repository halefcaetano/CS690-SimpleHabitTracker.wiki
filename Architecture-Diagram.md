# 🏗️ Architecture Diagram

This diagram represents the **system architecture** of the **Habit Tracker Application**, illustrating the flow of data between the **User Interface (UI), Business Logic, and Data Storage layers**.

---

## 📷 **Architecture Diagram**
![Architecture Diagram](https://github.com/halefcaetano/CS690-SimpleHabitTracker/blob/main/image10.png?raw=true)  

---

## 🔹 **System Layers & Components**

### **1️⃣ User Interface (UI Layer)**
- **Habit Manager**: Allows users to create, edit, and delete habits.
- **Progress Tracker**: Enables users to log progress and view habit tracking history.

### **2️⃣ Business Logic Layer**
- **Habit Service**: Processes habit-related actions (add, edit, delete).
- **Progress Service**: Manages progress tracking, ensuring consistency.
- **Validation Module**: Ensures correct data input and prevents errors.
- **Data Storage Module**: Interfaces with the storage system to save and retrieve data.

### **3️⃣ Data Storage Layer**
- **Local Storage (File System / Database)**: Stores all habit and progress tracking data persistently.

---

## 🔄 **Data Flow in the System**

✅ **How data moves between the layers:**

1️⃣ **User Action (UI Layer)**
   - A user adds a habit using **Habit Manager**.
   - A user logs progress using **Progress Tracker**.

2️⃣ **Processing (Business Logic Layer)**
   - The request is sent to **Habit Service**, which validates and processes the request.
   - The **Progress Service** updates the user’s progress records.

3️⃣ **Storage & Retrieval (Data Layer)**
   - The **Data Storage Module** saves or retrieves information from **Local Storage (Database/File System)**.
   - Updated data is sent back to the **UI Layer** for display.

---

## 🛠️ **Technologies Used**

| Component          | Technology |
|-------------------|------------|
| User Interface   | .NET 8 (C#) - Console App |
| Business Logic   | C# (Service Classes) |
| Data Storage     | JSON File or SQLite Database |
| Diagram Tool     | Excalidraw for UML Diagrams |

---

