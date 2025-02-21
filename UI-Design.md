# 🖥️ UI Design  

The user interface is based on a **simple console-based design** where users interact using keyboard inputs.

---

## 🌟 Main Menu  
When the program starts, the system presents the following options:  

```
🔹 Simple Habit Tracker 🔹  
1️⃣ Add a Habit  
2️⃣ Log Progress  
3️⃣ View Summary  
4️⃣ Edit a Habit  
5️⃣ Delete a Habit  
6️⃣ Exit  
```

---

## 📝 Adding a Habit  
### **Steps:**  
```
1️⃣ User selects "Add Habit" from the menu.  
2️⃣ System asks for the habit name.  
3️⃣ User enters habit name (e.g., "Drink Water").  
4️⃣ The habit is saved and added to the list.  
5️⃣ The updated habit list is displayed for confirmation.  
```

### **Example Console Output:**  
```
Enter the name of the habit: Drink Water  
✅ Habit 'Drink Water' added successfully.  

📋 Your Tracked Habits:  
- Drink Water  
- Read 10 Pages  
```

---

## 📊 Logging Progress  
### **Steps:**  
```
1️⃣ User selects "Log Progress" from the menu.  
2️⃣ The system displays the list of habits as a reminder.  
3️⃣ System asks which habit to update.  
4️⃣ User enters the habit name.  
5️⃣ System asks "How many days do you want to log?"  
6️⃣ User enters a number (e.g., "2") if they forgot to log a previous day.  
7️⃣ System increases the habit's progress count and confirms the update.  
```

### **Example Console Output:**  
```
🔹 Your Tracked Habits:  
- Drink Water  
- Read 10 Pages  

Enter the habit name: Drink Water  
Enter the number of days to log: 2  
✅ Logged 2 day(s) for 'Drink Water'. Total: 3 times.  
```

---

## 📅 Viewing Summary  
### **Steps:**  
```
1️⃣ User selects "View Summary" from the menu.  
2️⃣ The system asks:  
   - "View all habits (A) or a specific habit (S)?"  
3️⃣ If "All Habits", the system displays all habits and their progress.  
4️⃣ If "Specific Habit", the system asks for the habit name and shows progress only for that habit.  
```

### **Example Console Output:**  
```
📊 Habit Progress Summary  

📋 Your Tracked Habits:  
- Drink Water: 3 times  
- Read 10 Pages: 1 time  

View all habits (A) or a specific habit (S)? S  
Enter the habit name: Drink Water  
📌 Drink Water: 3 times  
```

---

## ✏️ Editing a Habit  
### **Steps:**  
```
1️⃣ User selects "Edit Habit" from the menu.  
2️⃣ System displays current habits.  
3️⃣ User enters the old habit name.  
4️⃣ User enters the new habit name.  
5️⃣ System renames the habit and confirms the change.  
```

### **Example Console Output:**  
```
📋 Your Tracked Habits:  
- Drink Water  
- Read 10 Pages  

Enter the habit name to edit: Drink Water  
Enter the new name for the habit: Hydration  
✅ Habit renamed from 'Drink Water' to 'Hydration'.  
```

---

## 🗑️ Deleting a Habit  
### **Steps:**  
```
1️⃣ User selects "Delete Habit" from the menu.  
2️⃣ System displays current habits.  
3️⃣ User enters the habit name to delete.  
4️⃣ System removes the habit and confirms deletion.  
```

### **Example Console Output:**  
```
📋 Your Tracked Habits:  
- Drink Water  
- Read 10 Pages  

Enter the habit name to delete: Drink Water  
🗑️ Habit 'Drink Water' deleted successfully.  
```

---

### **✅ What to Do Next?**
📍 **Replace your current UI Design section with this updated version in your GitHub Wiki.**  
📍 **Click "Save Changes".**  
📍 **Your UI documentation will now be fully clear and user-friendly! 🚀**  

🔥 **Now, your UI section is perfect! Let me know if you need any final tweaks!** 😊
