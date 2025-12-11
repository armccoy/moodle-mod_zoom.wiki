## Data Flow

### Meeting Creation Flow (Complete)

```
┌─ INSTRUCTOR IN MOODLE ────────────────────────────────────────┐
│                                                                │
│  1. Navigate to: Course > Add Activity > Zoom Meeting          │
│                                                                │
│  2. Fill form:                                                 │
│     - Title: "Linear Algebra Lecture"                          │
│     - Start: Dec 15, 2025, 14:00                               │
│     - Duration: 1 hour                                         │
│     - Password: Ab123@                                         │
│     - [Submit]                                                 │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ MOODLE FORM PROCESSING ──────────────────────────────────────┐
│                                                                │
│  3. Client-side validation (JavaScript)                        │
│     - Checks: required fields, date format, etc.               │
│     ✓ Passes                                                   │
│                                                                │
│  4. POST to form handler (mod.php)                             │
│     ↓                                                          │
│  5. Server-side validation (mod_form.php::validation())        │
│     - Check: title not empty ✓                                 │
│     - Check: start_time > now ✓                                │
│     - Check: duration > 0 ✓                                    │
│     - Check: password regex ✓                                  │
│     ✓ All validation passes                                    │
│                                                                │
│  6. Data post-processing (mod_form.php::data_postprocessing()) │
│     - Convert "1 hour" → 3600 seconds                          │
│     - Format timestamp for storage                             │
│     ↓                                                          │
│  7. Moodle calls: lib.php::zoom_add_instance($data, $mform)   │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ DATABASE INSERT (Moodle) ────────────────────────────────────┐
│                                                                │
│  8. Insert record into mdl_zoom:                               │
│     ├─ name = "Linear Algebra Lecture"                         │
│     ├─ course = 2 (course ID)                                  │
│     ├─ start_time = 1766410800 (Dec 15, 2025, 14:00 UTC)       │
│     ├─ duration = 3600                                         │
│     ├─ password = "Ab123@"                                     │
│     ├─ meeting_id = -1 (placeholder)                           │
│     ├─ timecreated = now()                                     │
│     ↓                                                          │
│  9. Get inserted ID = 42                                       │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ ZOOM API CALL ───────────────────────────────────────────────┐
│                                                                │
│  10. Prepare Zoom meeting data:                                │
│      $payload = {                                              │
│        "topic": "Linear Algebra Lecture",                      │
│        "type": 2,                                              │
│        "start_time": "2025-12-15T14:00:00Z",                   │
│        "duration": 60,                                         │
│        "password": "Ab123@",                                   │
│        "settings": {                                           │
│          "host_video": true,                                   │
│          "participant_video": true,                            │
│          "join_before_host": false,                            │
│          "waiting_room": true,                                 │
│          "audio": "both",                                      │
│          "mute_upon_entry": false                              │
│        }                                                       │
│      }                                                         │
│                                                                │
│  11. Call webservice.php::create_meeting($host_id, $payload):  │
│      ├─ Build endpoint: /users/{host_id}/meetings              │
│      ├─ Get OAuth token via get_access_token()                 │
│      ├─ POST to https://zoom.us/v2/users/.../meetings          │
│      ├─ [NETWORK REQUEST TO ZOOM]                              │
│      ↓                                                         │
│  12. Zoom processes, creates meeting, returns:                 │
│      {                                                         │
│        "id": 95832937203,                                      │
│        "uuid": "d0wJ3fXjTa2...",                               │
│        "join_url": "https://us06web.zoom.us/j/95832937203",    │
│        "start_url": "https://us06web.zoom.us/s/95832937203",   │
│        "password": "Ab123@",                                   │
│        "start_time": "2025-12-15T14:00:00Z",                   │
│        "duration": 60                                          │
│      }                                                         │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ UPDATE MOODLE RECORD ────────────────────────────────────────┐
│                                                                │
│  13. Update mdl_zoom record (ID 42):                            │
│      ├─ meeting_id = 95832937203 (from Zoom)                   │
│      ├─ join_url = https://us06web.zoom.us/j/95832937203       │
│      ├─ start_url = https://us06web.zoom.us/s/95832937203      │
│      ├─ timemodified = now()                                   │
│      ↓                                                         │
│  14. Log event: meeting_created                                │
│      {                                                         │
│        'eventname' => '\\mod_zoom\\event\\meeting_created',     │
│        'objectid' => 42,                                       │
│        'context' => context_module,                            │
│        'other' => ['meeting_id' => 95832937203]                │
│      }                                                         │
│                                                                │
│  15. Return to view.php with success message                   │
│      "Meeting created successfully"                            │
│                                                                │
└──────────────────────────────────────────────────────────────┘
```

---

### Student Participation Flow

```
┌─ STUDENT IN MOODLE ───────────────────────────────────────────┐
│                                                                │
│  1. Student logs in, views course                              │
│                                                                │
│  2. Sees Zoom activity: "Linear Algebra Lecture"               │
│                                                                │
│  3. Clicks activity → loads view.php                           │
│                                                                │
│  4. view.php queries mdl_zoom (ID 42):                         │
│     ├─ Retrieves: name, start_time, duration, join_url, etc.  │
│     ├─ Checks: has student enrolled? ✓                        │
│     ├─ Renders: activity info + "Join" button                 │
│                                                                │
│  5. Student clicks "Join Zoom Meeting"                         │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ ZOOM REDIRECT ───────────────────────────────────────────────┐
│                                                                │
│  6. URL: https://us06web.zoom.us/j/95832937203?uname=John%20Doe
│                                                                │
│  7. Browser redirects to Zoom website                          │
│                                                                │
│  8. Zoom checks:                                               │
│     ├─ Meeting exists? ✓ (meeting_id 95832937203)              │
│     ├─ Password required? ✓ Yes                                │
│     ├─ Waiting room enabled? ✓ Yes                             │
│     └─ Auto-populate name: "John Doe" (from uname param)       │
│                                                                │
│  9. Zoom prompts: "Enter Password"                             │
│     Student enters: Ab123@                                    │
│     ✓ Correct password                                        │
│                                                                │
│  10. Zoom places in waiting room                               │
│      Waiting room message: "Waiting for host to admit you"     │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ INSTRUCTOR HOSTING ──────────────────────────────────────────┐
│                                                                │
│  11. Instructor clicks "Start Zoom Meeting"                    │
│      (from Moodle or directly from Zoom start_url)             │
│                                                                │
│  12. Instructor sees waiting room with student names           │
│                                                                │
│  13. Instructor clicks "Admit All"                             │
│      Student admitted to meeting ✓                            │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ ATTENDANCE TRACKING ────────────────────────────────────────┐
│                                                                │
│  14. Zoom records in its database:                             │
│      - Participant: "John Doe" (john@student.edu)              │
│      - Join time: 2025-12-15 14:05:30 UTC                      │
│      - Leave time: 2025-12-15 15:02:15 UTC                     │
│      - Duration: 56 minutes 45 seconds                         │
│      - Client: web (browser)                                   │
│      - IP: 192.168.1.100                                       │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ REPORT SYNC (Scheduled Task) ────────────────────────────────┐
│                                                                │
│  15. Every 5 minutes: get_meeting_reports.php runs             │
│      (scheduled task)                                          │
│                                                                │
│  16. For each Zoom meeting:                                    │
│      ├─ Call Zoom API: GET /report/meetings/95832937203/participants
│      ├─ Zoom returns: list of participants with timestamps     │
│      ├─ For each participant:                                  │
│      │  ├─ Query mdl_user: find moodle user matching email     │
│      │  ├─ Insert/update mdl_zoom_meeting_participants:        │
│      │  │  ├─ user_id = 156 (John's Moodle ID)                 │
│      │  │  ├─ name = "John Doe"                                │
│      │  │  ├─ email = "john@student.edu"                       │
│      │  │  ├─ join_time = 1766415930                           │
│      │  │  ├─ leave_time = 1766419335                          │
│      │  │  ├─ duration = 3405 (seconds)                        │
│      │  │  └─ synced = 1                                       │
│      │  ↓                                                      │
│      │  If grading enabled:                                    │
│      │  ├─ Calculate grade based on duration                   │
│      │  ├─ Update mdl_grades table                             │
│      │  └─ Grade appears in Gradebook                          │
│      │                                                         │
│      └─ Log sync completion                                    │
│                                                                │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌─ INSTRUCTOR VIEWS REPORT ────────────────────────────────────┐
│                                                                │
│  17. Instructor clicks: Zoom Activity > Report tab              │
│                                                                │
│  18. view.php::print_attendance_report() executes:             │
│      ├─ Query mdl_zoom_meeting_participants for this meeting   │
│      ├─ Join with mdl_user to get user info                    │
│      ├─ Render table:                                          │
│      │  ┌──────────────┬────────────────┬───────────┐          │
│      │  │ Name         │ Email          │ Duration  │          │
│      │  ├──────────────┼────────────────┼───────────┤          │
│      │  │ John Doe     │ john@st.edu    │ 56 min    │          │
│      │  │ Jane Smith   │ jane@st.edu    │ 59 min    │          │
│      │  └──────────────┴────────────────┴───────────┘          │
│      └─ Download as CSV option available                       │
│                                                                │
└──────────────────────────────────────────────────────────────┘
```