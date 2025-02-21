# CS690 Simple Habit Tracker

## 📌 Business Requirements  
Scenario: A Day in the Life of Maya
Maya struggles to maintain habits like drinking water, stretching, and reading.
Existing habit trackers feel too rigid, making it hard for her to stay consistent.

She wants a simple, flexible way to track her daily progress without feeling overwhelmed.

🌟 Goals of This App:
✅ Simple & Flexible Tracking – Users can manually log habits and adjust progress if they forget to track on time.
✅ Quick & Intuitive Logging – Users can increment habit progress manually instead of an automatic counter.
✅ Personalized Summaries – Users can filter progress reports by habit to focus on specific areas.
✅ Motivational Streaks – Users can view their longest streaks & personal bests for extra motivation.

🔒 Constraints:
🚀 Must be a console application (no graphical UI).
💻 Built using .NET 8 (C#) for cross-platform compatibility.
🌐 Should not require online connectivity (fully offline functionality).


---

## 🎯 Use Cases  

### 📝 Use Case 1: Add a Habit  
**User Goal:** Add a new habit to track.  
**Steps:**  
1️⃣ User selects "Add Habit".  
2️⃣ User enters the name of the habit (e.g., "Drink Water").  
3️⃣ The habit is saved in the system.  

✅ **Success Outcome:** Habit is stored and displayed in the list.  

### 📊 Use Case 2: Log Progress  
**User Goal:** Log progress for a habit.  
**Steps:**  
1️⃣ User selects "Log Progress".  
2️⃣ User enters the habit name.  
3️⃣ The app increases the counter for that habit.  

✅ **Success Outcome:** The updated progress is displayed.  

### 📅 Use Case 3: View Summary  
**User Goal:** See progress for all tracked habits.  
**Steps:**  
1️⃣ User selects "View Summary".  
2️⃣ The app displays all habits and their progress.  

✅ **Success Outcome:** The user sees their habit progress in a simple format.  

---

## 🔍 Functional Requirements  
- [#2](https://github.com/roadswitcher/cs690_final_project/issues/2) **Add a Habit**  
- [#3](https://github.com/roadswitcher/cs690_final_project/issues/3) **Log Progress**  
- [#4](https://github.com/roadswitcher/cs690_final_project/issues/4) **View Summary**  
- [#NEW](https://github.com/roadswitcher/cs690_final_project/issues/NEW) **Edit a Habit**  
- [#NEW](https://github.com/roadswitcher/cs690_final_project/issues/NEW) **Delete a Habit**  

---

## ⚙️ Non-Functional Requirements  
- [#7](https://github.com/roadswitcher/cs690_final_project/issues/7) **Must Work on .NET 8**  
- [#5](https://github.com/roadswitcher/cs690_final_project/issues/5) **Console-Based UI**  
- [#NEW](https://github.com/roadswitcher/cs690_final_project/issues/NEW) **Performance: Must respond within 1 second**  
- [#NEW](https://github.com/roadswitcher/cs690_final_project/issues/NEW) **Storage: Should allow at least 1000 habits per user**  
- [#NEW](https://github.com/roadswitcher/cs690_final_project/issues/NEW) **UI should work on mobile and desktop**  

---

## 🖥️ UI Design  
The user interface is based on a **console-based** design where users interact using keyboard inputs.

### 🌟 Main Menu  
- The system presents three main options:  
  1️⃣ Add a Habit  
  2️⃣ Log Progress  
  3️⃣ View Summary  

### 📝 Adding a Habit  
- User selects **"Add Habit"** from the menu.  
- System asks for the habit name.  
- User enters habit name (e.g., "Drink Water").  
- The habit is **saved** and displayed in the habit list.  

### 📊 Logging Progress  
- User selects **"Log Progress"** from the menu.  
- System asks which habit to update.  
- User enters the habit name.  
- System increases the habit's progress count and confirms the update.  

### 📅 Viewing Summary  
- User selects **"View Summary"** from the menu.  
- The system displays a **list of habits** along with their progress.  

🔗 **[View Full UI Design](https://github.com/roadswitcher/cs690_final_project/wiki/UI-Design)**  

---

