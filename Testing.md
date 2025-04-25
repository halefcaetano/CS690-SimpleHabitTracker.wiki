# Testing

## Framework
This project uses [xUnit](https://xunit.net/) for unit testing.

## How to Run Tests
Make sure you have .NET 8 installed.

In your terminal:
dotnet test


## What’s Covered

- HabitService.cs:
  - Add habits
  - Retrieve habits

## Files
- SimpleHabitTracker.Tests/HabitServiceTests.cs
- SimpleHabitTracker.Tests/SimpleHabitTracker.Tests.csproj

## Example Test
```csharp
[Fact]
public void CanAddHabit()
{
    var service = new HabitService();
    service.AddHabit("Workout");

    var habits = service.GetHabits();
    Assert.Single(habits);
    Assert.Equal("Workout", habits[0].Name);
}


6. Scroll down and click **“Save Page”**

✅ Done! That covers your testing documentation.

---

## 🏷️ **STEP 6 – Create a GitHub Release (v2.0.0)**

This marks your official project version for grading.

---

### 📍 On GitHub:

1. Go to the repo homepage

2. Click the **“Releases”** tab (top menu)

3. Click **“Draft a new release”**

4. **Tag version:** `v2.0.0`  
   (If it asks you to create the tag, check the box.)

5. **Release title:** `Stable Version` or `v2.0.0 Final Release`

6. **Description:**

```markdown
Includes all required features:
- Add habits
- Log progress
- View summary
- Modular code structure
- Unit tests with xUnit
