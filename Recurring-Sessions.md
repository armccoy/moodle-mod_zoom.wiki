## Recurring Sessions - Comprehensive Guide

### How Recurring Works in Zoom

When you create a recurring meeting in Zoom:
- Zoom creates a "series" with one meeting ID
- Each occurrence gets unique UUID
- All UUIDs linked to same meeting_id
- Reports show each occurrence separately

**In Moodle**:
- One activity = One meeting series
- Students see single activity in course
- Clicking shows all occurrences
- Each occurrence has own join_url, password

---

### Recurring Configuration Examples

#### Daily Recurrence

```
Recurring: ✓ (checked)
Recurrence Type: Daily
Repeat Interval: 2
Start Time: Monday 10:00 AM
Duration: 1 hour
End Date: December 31, 2025
```

**Result**: Meeting every 2 days starting Monday 10:00 AM through December 31

**Occurrences**:
- Dec 1 (Monday) 10:00
- Dec 3 (Wednesday) 10:00
- Dec 5 (Friday) 10:00
- etc.

---

#### Weekly Recurrence

```
Recurring: ✓
Recurrence Type: Weekly
Repeat Interval: 1
Occurs On: Monday ✓, Wednesday ✓, Friday ✓
Start Time: 09:00 AM
Duration: 50 minutes
End Date: March 31, 2026
```

**Result**: Every Monday, Wednesday, Friday at 09:00 AM until March 31

**Use Case**: Standard academic lecture schedule

---

#### Monthly Recurrence - Fixed Day

```
Recurring: ✓
Recurrence Type: Monthly
Occurs On: Day 15
Start Time: 2:00 PM
Duration: 1 hour 30 minutes
End Date: December 31, 2025
```

**Result**: 15th of every month at 2:00 PM

**Edge Case**: February has 28/29 days, so no February 15 occurrence if skipped.

---

#### Monthly Recurrence - Relative Day

```
Recurring: ✓
Recurrence Type: Monthly
Occurs On: Third Tuesday
Start Time: 3:00 PM
Duration: 1 hour
End Date: December 31, 2025
```

**Result**: Third Tuesday of every month at 3:00 PM

**Occurrences** (2025):
- December 16 (3rd Tuesday) 3:00 PM

**Occurrences** (2026):
- January 20 (3rd Tuesday) 3:00 PM
- February 17 (3rd Tuesday) 3:00 PM
- etc.

---

#### No Fixed Time (Office Hours)

```
Recurring: ✓
Recurrence Type: No Fixed Time
```

**Behavior**:
- Start Time and Duration fields hidden
- Meeting available "always"
- Each join creates new session
- No scheduled occurrences

**Use Case**: Drop-in office hours, tutoring sessions, help desk availability

---

### Ending Recurring Meetings

#### End by Date

```
End Date Option: By Date
End Date: December 31, 2025
```

Recurrence continues up to and including the specified date.

**Example**:
- Pattern: Every Monday
- End Date: Dec 31, 2025 (Thursday)
- **Last Occurrence**: Monday, Dec 29, 2025

---

#### End after N Occurrences

```
End Date Option: After N Occurrences
End Times: 10
```

Recurrence stops after exactly 10 meetings.

**Example**:
- Pattern: Every Monday
- End after: 10 occurrences
- **Result**: Meeting occurs exactly 10 times (10 Mondays)