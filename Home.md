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

📝 Use Case 1: Add a New Habit
User Goal: Add a new habit to track.

Steps:
1️⃣ User selects "Add Habit".
2️⃣ User enters the habit name (e.g., "Drink Water").
3️⃣ The habit is saved in the system.

✅ Success Outcome: The habit is stored and displayed in the list of tracked habits.

📊 Use Case 2: Log Progress (with Manual Adjustment)
User Goal: Log progress for a habit.

Steps:
1️⃣ User selects "Log Progress".
2️⃣ User enters the habit name.
3️⃣ User is asked: "How many days do you want to log?"
4️⃣ User enters a number (e.g., "2" if they forgot to log a previous day).
5️⃣ The app increases the counter by the entered value.

✅ Success Outcome: The updated progress is displayed with the correct number of days logged.

📅 Use Case 3: View Summary (Filtered by Habit)
User Goal: See progress for all or a specific tracked habit.

Steps:
1️⃣ User selects "View Summary".
2️⃣ The app asks: "View all habits or a specific habit?"
3️⃣ If "All Habits", the app displays all habits with their progress.
4️⃣ If "Specific Habit", the app asks for the habit name and shows progress only for that habit.

✅ Success Outcome: The user sees habit progress in a clear and customizable format.

🏆 Use Case 4: View Habit Streaks & Leaderboard
User Goal: See streaks and personal bests for motivation.

Steps:
1️⃣ User selects "View Streaks & Leaderboard".
2️⃣ The app displays the longest streaks for each habit.
3️⃣ (Optional) If a leaderboard is included, the app ranks habits based on streaks.

✅ Success Outcome: The user can see their best streaks, encouraging consistency.


---

## 🔍 Functional Requirements
#2 Add a Habit
Description: The system must allow users to add a new habit to track.

Input: Habit name (e.g., Drink Water).
Processing: The habit is stored in the system.
Output: The new habit is displayed in the list of tracked habits.
✅ Success Criteria: Users can create and track multiple habits.

#3 Log Progress (with Manual Adjustment)
Description: Users must be able to log progress for a habit, including manual adjustments.

Input: Habit name and the number of days to log.
Processing: The system increases the counter by the entered number.
Output: The updated habit progress is displayed.
✅ Success Criteria: Users can log multiple days at once, making tracking more flexible.

#4 View Summary (Filtered by Habit)
Description: Users can view a summary of all habits or filter by a specific habit.

Input: User selects "All Habits" or enters a specific habit name.
Processing: The system retrieves and displays the relevant progress.
Output: The habit summary is displayed based on the selected filter.
✅ Success Criteria: Users can view detailed habit summaries.

#NEW Edit a Habit
Description: Users must be able to edit an existing habit’s name.

Input: Old habit name and new habit name.
Processing: The system renames the habit while keeping the progress.
Output: The updated habit name is displayed in the list.
✅ Success Criteria: Users can modify habit names without losing data.

#NEW Delete a Habit
Description: Users must be able to remove a habit from their list.

Input: Habit name to delete.
Processing: The system removes the habit and all its associated data.
Output: The habit no longer appears in the list.
✅ Success Criteria: Users can delete unnecessary habits.

## ⚙️ Non-Functional Requirements
#7 Must Work on .NET 8
The application must be developed using .NET 8 (C#) to ensure compatibility and maintainability.
✅ Compliance: The application follows the latest .NET standards.

#5 Console-Based UI
The user interface must be a text-based console application with clear navigation and interaction.
✅ Compliance: The application runs fully in the console environment.

#NEW Performance: Must Respond Within 1 Second
The system must execute any user request within 1 second to ensure a smooth experience.
This applies to adding habits, logging progress, editing, deleting, and viewing summaries.
✅ Success Criteria: No noticeable lag during normal use.

#NEW Storage: Should Allow at Least 1000 Habits Per User
The system must be able to store and manage at least 1000 habits per user without performance issues.
The storage should be optimized to prevent slowdowns as habit count increases.
✅ Success Criteria: Users can track a large number of habits without performance degradation.

#NEW UI Should Work on Mobile and Desktop
The console UI must be responsive on both desktop and mobile environments (if running in a mobile-friendly terminal).
However, a dedicated mobile app (GUI) is not required in this version.
✅ Success Criteria: The application should work properly when accessed from a mobile terminal emulator.


  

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

