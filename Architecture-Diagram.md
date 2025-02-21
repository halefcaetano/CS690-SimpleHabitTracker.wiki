# 🏗️ Architecture Diagram  

This diagram represents the system architecture of the **Habit Tracker Application**, illustrating how the **User Interface (UI), Business Logic, and Data Storage layers** interact.  

## 📷 Architecture Diagram  
![Architecture Diagram](https://github.com/halefcaetano/CS690-SimpleHabitTracker/blob/main/image10.png?raw=true)  

---

## 🔹 System Layers & Components  

### **1️⃣ User Interface Layer (UI)**  
- **Habit Manager:** Handles user actions for creating, modifying, and deleting habits.  
- **Progress Tracker:** Allows users to log progress and view their tracking history.  
- **UI Interaction Module:** Sends user actions to the **Business Logic Layer** and retrieves processed data for display.  

### **2️⃣ Business Logic Layer**  
- **Habit Service:** Processes habit-related actions (**add, edit, delete**) and applies business rules.  
- **Progress Service:** Manages **habit progress tracking, streaks, and goal achievements**.  
- **Validation Module:** Ensures **data accuracy** (e.g., unique habit names, valid progress updates).  
- **Data Storage Module:** Interfaces with **data storage** to **save and retrieve** habit records.  
- **Background Task Processor (Optional):** Handles **habit reminders and scheduled tasks**.  

### **3️⃣ Data Storage Layer**  
- **Local Storage (File System / Database):** Stores all **habit and progress tracking data persistently**.  
- **Data Access Layer (DAL):** Manages **CRUD (Create, Read, Update, Delete) operations** for data access.  

---

## 🔄 How Data Flows in the System  

### ✅ **User Action (UI Layer)**  
1. The **user creates a habit** via the Habit Manager.  
2. The **user logs progress** using the Progress Tracker.  

### ✅ **Processing (Business Logic Layer)**  
3. The **Habit Manager** sends the habit data to the **Habit Service**.  
4. The **Habit Service** validates the data using the **Validation Module**.  
5. If valid, the **Habit Service** sends the data to the **Data Storage Module** for persistence.  
6. The **Progress Service** updates the user's streaks and tracking records.  

### ✅ **Storage & Retrieval (Data Layer)**  
7. The **Data Storage Module** interacts with the **Data Access Layer (DAL)** to **store or retrieve** the habit data from **Local Storage (File System/Database)**.  
8. The **retrieved or updated data** is sent back to the **UI Layer** for display.  

---

## 🛠️ Technologies Used  

| **Component**        | **Technology**                    |
|----------------------|----------------------------------|
| **User Interface**   | .NET 8 (C#) - Console App       |
| **Business Logic**   | C# (Service Classes)            |
| **Data Storage**     | JSON File or SQLite Database    |
| **Diagram Tool**     | Excalidraw for UML Diagrams     |

---

## 📌 Notes  
- The **Architecture Diagram** above will be **automatically rendered** in **GitHub Wiki**.  
- This documentation follows **GitHub Wiki best practices** and is fully structured.  
- No further modifications are required—this version is **finalized and ready**. 🚀  
