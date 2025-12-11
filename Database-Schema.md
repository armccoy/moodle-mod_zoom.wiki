## Database Schema

### Table: mdl_zoom

Stores Zoom activity instances (one record per activity):

```sql
CREATE TABLE mdl_zoom (
    id INT(10) PRIMARY KEY AUTO_INCREMENT,
    course INT(10) NOT NULL,                   -- mdl_course.id
    name VARCHAR(255) NOT NULL,                -- Activity title
    intro LONGTEXT,                            -- Description
    introformat INT(4) DEFAULT 0,              -- Format: 0=plain, 1=HTML
    meeting_id VARCHAR(50),                    -- Zoom meeting_id (numeric string)
    host_id VARCHAR(50),                       -- Zoom user_id for host
    start_time INT(10),                        -- Unix timestamp
    duration INT(10),                          -- Seconds
    recurring INT(2) DEFAULT 0,                -- 1=recurring, 0=one-time
    recurrence_type INT(2),                    -- 1=daily, 2=weekly, 3=monthly, 4=notime
    repeat_interval INT(3),                    -- Every N days/weeks/months
    weekly_days VARCHAR(50),                   -- "1,3,5" = Mon,Wed,Fri (0-6)
    monthly_repeat_option INT(2),              -- 1=day, 2=week
    monthly_day INT(3),                        -- 1-31 for fixed day
    monthly_week INT(2),                       -- 1=first, 2=second, -1=last
    monthly_week_day INT(2),                   -- 0-6 (Sun-Sat)
    end_date_option INT(2),                    -- 1=by_date, 2=after_times
    end_date_time INT(10),                     -- Unix timestamp for end date
    end_times INT(3),                          -- Number of occurrences
    webinar INT(2) DEFAULT 0,                  -- 1=webinar, 0=meeting
    password VARCHAR(50),                      -- Meeting passcode
    option_jbh INT(2) DEFAULT 0,               -- join_before_host
    option_host_video INT(2),                  -- 1=on, 0=off
    option_participants_video INT(2),          -- Participant video
    option_audio INT(2),                       -- 1=telephony, 2=voip, 3=both
    option_mute_upon_entry INT(2),             -- Mute on join
    option_waiting_room INT(2),                -- Waiting room enabled
    option_encryption_type VARCHAR(20),        -- "enhanced" or "e2e"
    option_authenticated_users INT(2),         -- Require Zoom login
    show_schedule INT(2),                      -- Display on course page
    show_media INT(2),                         -- Display media options
    show_security INT(2),                      -- Display security options
    registration INT(2),                       -- 0=off, 1=auto, 2=manual
    alternative_hosts TEXT,                    -- Email CSV
    timemodified INT(10) NOT NULL,
    timecreated INT(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Key indexes:
KEY idx_course (course)
KEY idx_meeting_id (meeting_id)
UNIQUE idx_course_instance (course, id)
```

---

### Table: mdl_zoom_meeting_details

Stores occurrences of recurring meetings:

```sql
CREATE TABLE mdl_zoom_meeting_details (
    id INT(10) PRIMARY KEY AUTO_INCREMENT,
    meeting_id VARCHAR(50) NOT NULL,           -- mdl_zoom.meeting_id
    uuid VARCHAR(255) NOT NULL UNIQUE,         -- Occurrence UUID from Zoom
    occurrence_num INT(3),                     -- Which occurrence (1, 2, 3...)
    start_time INT(10),                        -- Start of this occurrence
    duration INT(10),                          -- Duration seconds
    created_at INT(10)                         -- When synced
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Indexes:
KEY idx_meeting_id (meeting_id)
UNIQUE KEY idx_uuid (uuid)
```

---

### Table: mdl_zoom_meeting_participants

Stores attendance/participation reports:

```sql
CREATE TABLE mdl_zoom_meeting_participants (
    id INT(10) PRIMARY KEY AUTO_INCREMENT,
    zoom_id INT(10),                           -- mdl_zoom.id
    user_id INT(10),                           -- mdl_user.id (may be 0 if guest)
    meeting_id VARCHAR(50),                    -- Zoom meeting_id
    uuid VARCHAR(255),                         -- Occurrence UUID
    email VARCHAR(255),                        -- Participant email
    name VARCHAR(255),                         -- Participant display name
    join_time INT(10),                         -- Unix timestamp join
    leave_time INT(10),                        -- Unix timestamp leave
    duration INT(10),                          -- Seconds (leave - join)
    client_type VARCHAR(50),                   -- web, android, iphone, windows, etc.
    ip_address VARCHAR(50),                    -- Network IP
    user_qos_id VARCHAR(255),                  -- Zoom QoS identifier
    synced INT(2) DEFAULT 0                    -- 1=synced from Zoom, 0=pending
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Indexes:
KEY idx_zoom_id (zoom_id)
KEY idx_user_id (user_id)
KEY idx_meeting_id (meeting_id)
KEY idx_email (email)
```

---

### Table: mdl_zoom_meeting_recordings

Stores recording metadata:

```sql
CREATE TABLE mdl_zoom_meeting_recordings (
    id INT(10) PRIMARY KEY AUTO_INCREMENT,
    zoom_id INT(10),                           -- mdl_zoom.id
    uuid VARCHAR(255),                         -- Recording UUID
    recording_id VARCHAR(255) UNIQUE,          -- Zoom recording ID
    meeting_id VARCHAR(50),                    -- Zoom meeting_id
    topic VARCHAR(255),                        -- Recording title
    download_url VARCHAR(500),                 -- Download link
    play_url VARCHAR(500),                     -- Playback link
    start_time INT(10),                        -- Recording start
    end_time INT(10),                          -- Recording end
    file_type VARCHAR(50),                     -- mp4, m4a, vtt, etc.
    file_size BIGINT,                          -- Bytes
    status VARCHAR(50),                        -- completed, processing, failed
    deleted INT(2) DEFAULT 0                   -- 1=admin deleted, 0=active
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Indexes:
KEY idx_zoom_id (zoom_id)
KEY idx_meeting_id (meeting_id)
UNIQUE KEY idx_recording_id (recording_id)
```