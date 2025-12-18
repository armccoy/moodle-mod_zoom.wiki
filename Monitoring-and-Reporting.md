## Monitoring and Reporting

### Attendance Reports

**Access**: Admin > Reports > Zoom Attendance

Or: Course > Zoom Activity > **Report** tab (instructor view)

**Data Displayed**:

| Field            | Description                              |
|------------------|------------------------------------------|
| Participant Name | From Zoom registrant or input            |
| Email            | From Zoom registrant data                |
| Join Time        | When participant entered (HH:MM)         |
| Leave Time       | When participant exited (HH:MM)          |
| Duration         | Total time in meeting (minutes)          |
| Client Type      | web, android, iphone, windows, mac, etc. |
| IP Address       | Network IP address                       |
| Recording Status | Recorded or not recorded                 |

---

### Meeting Reports Task

If you need to disable the `get_meeting_reports` task, go to Site administration -> Server -> Scheduled tasks -> 
Get meeting report from Zoom -> Edit and check the Disabled checkbox to turn off the task.

---

### Report Synchronization

Plugin downloads reports from Zoom automatically via scheduled task:

**Process** (runs every 5-10 minutes):

1. Query all Zoom meetings in Moodle
2. For each meeting: Call Zoom API
   ```
   GET /report/meetings/{meetingId}/participants
   ```
3. Receive participant list with join/leave times
4. Save to `mdl_zoom_meeting_participants` table
5. If grading enabled: Calculate and update grade

**Storage**: Data persists even after meeting ends, enabling historical reports.