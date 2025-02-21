# 🏗️ Architecture Diagram  

This diagram represents the system architecture of the **Habit Tracker Application**, illustrating how the **User Interface (UI), Business Logic, and Data Storage layers** interact.  

## 📷 Architecture Diagram  
![Architecture Diagram](https://github.com/halefcaetano/CS690-SimpleHabitTracker/blob/main/image10.png?raw=true)  

## 🔹 System Layers & Components  

### **1️⃣ User Interface Layer (UI)**  
- **Habit Manager:** Allows users to create, modify, and delete habits.  
- **Progress Tracker:** Enables users to log progress and view their habit history.  
- **UI Interaction Module:** Connects the UI to the **Business Logic Layer**, sending user actions and retrieving processed data.  

### **2️⃣ Business Logic Layer**  
- **Habit Service:** Processes habit-related actions (**add, edit, delete**) and enforces business rules.  
- **Progress Service:** Manages **progress tracking, streaks, and goal achievements**.  
- **Validation Module:** Ensures **correct data input** (e.g., unique habit names, logical progress updates).  
- **Data Storage Module:** Interacts with the **storage system** to **save and retrieve** data.  
- **Background Task Processor (Optional):** Manages **habit reminders or scheduled tasks**.  

### **3️⃣ Data Storage Layer**  
- **Local Storage (File System / Database):** Stores all **habit and progress tracking data persistently**.  
- **Data Access Layer (DAL):** Handles **CRUD operations** between the **Business Logic Layer and Data Storage**.  

## 🔄 How Data Flows in the System  

### ✅ **User Action (UI Layer)**  
1. A user **adds a habit** via the Habit Manager.  
2. A user **logs progress** using the Progress Tracker.  

### ✅ **Processing (Business Logic Layer)**  
3. The request is sent to the **Habit Service**, which **validates** and **processes** the request.  
4. The **Progress Service** updates the user’s progress records and streaks.  

### ✅ **Storage & Retrieval (Data Layer)**  
5. The **Data Storage Module** saves/retrieves data from **Local Storage (Database/File System)**.  
6. The updated data is sent back to the **UI Layer** for display.  

---

## 🛠️ Technologies Used  

| **Component**        | **Technology**                    |
|----------------------|----------------------------------|
| **User Interface**   | .NET 8 (C#) - Console App       |
| **Business Logic**   | C# (Service Classes)            |
| **Data Storage**     | JSON File or SQLite Database    |
| **Diagram Tool**     | Excalidraw for UML Diagrams     |

---
