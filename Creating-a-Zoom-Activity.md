## Creating a Zoom Activity

### Access Course Activity Creation

**Path**: Course Page > Add an activity > Zoom Meeting

### Activity Creation Form - Section by Section

#### SECTION: General

**Required Fields:**

1. **Activity Title**

    - Type: Text input (max 200 characters)
    - Displayed in course as activity name
    - Example: "Linear Algebra Lecture - Tuesday 2:00 PM"

2. **Description**

    - Type: WYSIWYG HTML editor
    - Information displayed to participants
    - Can include instructions, links, attachments
    - Example: "Lecture on eigenvalues and eigenvectors. Bring graphing calculator."

---

#### SECTION: Schedule

##### Start Time (Meeting Date and Time)

- **Type**: Date/Time selector widget
- **Time Increment**: 5-minute intervals
- **Default**: Current time + 1 hour
- **Time Zone**: Uses Moodle site timezone
- **Requirement**: Must be in the future

**Important Notes**:

- This is the UTC time Zoom will use to schedule the meeting
- Cannot be in the past
- If modified after creation, Zoom meeting will be updated automatically

---

##### Duration (Meeting Length)

- **Type**: Duration selector (number + unit)
- **Available Units**: Minutes, Hours, Days
- **Default**: 60 minutes (3600 seconds)
- **Display Format**: "1 hour 30 minutes" (localized)

**Behavior**:

- Zoom will end the meeting automatically after this duration
- Participants can rejoin before the duration expires
- If duration expires, meeting closes for new joins

---

##### Recurring (Is This a Recurring Meeting?)

- **Type**: Checkbox (Yes/No)
- **Default**: Depends on `defaultrecurring` configuration
- **Help Button**: Tooltips available

**If NOT Checked**:

- Meeting occurs only once
- Recurrence fields hidden

**If Checked**:

- Additional recurrence configuration fields become visible:
    - Recurrence Type
    - Repeat Interval
    - Weekly Options / Monthly Options
    - End Date Options

---

##### Recurrence Type (How Does It Repeat?)

**Visible Only If**: `recurring` is checked

- **Type**: Select dropdown
- **Options**:
    - `DAILY` (1): Every N day(s)
    - `WEEKLY` (2): Every N week(s) on selected days
    - `MONTHLY` (3): Every N month(s) on selected date/week
    - `NOTIME` (4): No fixed time (office hours style)

**Default**: If `defaultrecurring=1`, defaults to `NOTIME`

**Controls Display Of**:

- **DAILY**: Hides "Weekly Options" and "Monthly Options"
- **WEEKLY**: Shows "Weekly Options", hides "Monthly Options"
- **MONTHLY**: Shows "Monthly Options", hides "Weekly Options"
- **NOTIME**: Hides "Start Time" and "Duration" (always available)

---

##### Repeat Interval (How Often?)

**Visible Only If**: `recurring` is checked AND `recurrence_type` ≠ NOTIME

- **Type**: Select dropdown (values 1-90)
- **Default**: 1

**Meaning Depends On Recurrence Type**:

- **DAILY**: Repeat every N **days** (2 = every 2 days)
- **WEEKLY**: Repeat every N **weeks** (1 = every week)
- **MONTHLY**: Repeat every N **months** (3 = every 3 months)

---

##### Weekly Options (Which Days of Week?)

**Visible Only If**: `recurring` is checked AND `recurrence_type` = WEEKLY

- **Type**: Checkbox group (7 checkboxes, one per day)
- **Days**: Monday through Sunday (localized)
- **Stored As**: Comma-separated string "1,3,5" = Mon,Wed,Fri

**Example Configuration**:

```
Recurrence Type: Weekly
Repeat Interval: 1
Weekly Days: Monday ✓, Wednesday ✓, Friday ✓
Start Time: 09:00
```

**Result**: Meeting occurs every Monday, Wednesday, Friday at 09:00

---

##### Monthly Options (Which Day of Month?)

**Visible Only If**: `recurring` is checked AND `recurrence_type` = MONTHLY

Presents **two radio button options**:

**Option 1: Specific Day of Month**

- **Label**: "Day"
- **Value**: `ZOOM_MONTHLY_REPEAT_OPTION_DAY` (1)
- **Associated Field**: `monthly_day` (select 1-31)

**Example**: Select day 15 → Meeting occurs on the 15th of every month

**Edge Case**: If you select day 31, meeting won't occur in months with fewer than 31 days (Feb, Apr, Jun, Sep, Nov).

---

**Option 2: Relative Day of Week (First Tuesday, Last Friday, etc.)**

- **Label**: (No label, but clearly marked)
- **Value**: `ZOOM_MONTHLY_REPEAT_OPTION_WEEK` (2)
- **Associated Fields**:
    - `monthly_week` (select: 1=First, 2=Second, 3=Third, 4=Fourth, -1=Last)
    - `monthly_week_day` (select: 0=Sunday through 6=Saturday)

**Example**: Select "Third Tuesday" → Meeting occurs on 3rd Tuesday of every month at the same time

---

##### End Date Option (When Does Recurrence Stop?)

**Visible Only If**: `recurring` is checked AND `recurrence_type` ≠ NOTIME

Provides **two options** via radio buttons:

**Option 1: By Specific Date**

- **Radio Label**: "End by"
- **Value**: `ZOOM_END_DATE_OPTION_BY` (1)
- **Associated Field**: `end_date_time` (date selector)
- **Default**: Today + 7 days

**Meaning**: Recurrence continues up to and including the specified date.

**Example**:

- Pattern: Every Monday
- End Date: December 31, 2025 (Thursday)
- **Result**: Last occurrence on Monday, December 29, 2025

---

**Option 2: After N Occurrences**

- **Radio Label**: "End after"
- **Value**: `ZOOM_END_DATE_OPTION_AFTER` (2)
- **Associated Field**: `end_times` (select 1-50)
- **Displays**: "occurrences" (text)

**Meaning**: Recurrence stops after exactly N meetings, regardless of date.

**Example**:

```
Recurrence Type: Weekly (Monday)
Repeat Interval: 1
End after: 10 occurrences
```

**Result**: Meeting occurs exactly 10 times on Mondays, then stops.

---

#### SECTION: Security (Meeting Safety Options)

##### Require Passcode

- **Type**: Checkbox (on/off)
- **Label**: "Require password to join meeting"
- **Default**: 1 (checked) if creating new, (0) if empty during edit
- **Effect**: Toggles visibility of "Meeting Code" field

**Recommendation**: Enable for most institutional meetings to prevent unauthorized access.

---

##### Meeting Code (Password)

- **Type**: Text input
- **Max Length**: 10 characters
- **Allowed Characters**: a-z, A-Z, 0-9, @, _, *, -
- **Regex Validation**: `/^[a-zA-Z0-9@_*-]{1,10}$/`
- **Disallowed**: !, ", #, $, %, &, ', (, ), etc.

**Visible Only If**: `requirepasscode` is checked

**Auto-Generation**: If left blank, Zoom generates a password based on account settings.

**Help Text**: Displays password requirements based on your Zoom account security policy:

```
Password Requirements:
- At least 6 characters
- Must contain at least one letter and one number
- Password cannot contain meeting ID
```

---

##### Encryption Type

**Visible Only If**: `showencryptiontype` ≠ DISABLE (admin setting)

- **Type**: Radio button group (2 options)
- **Options**:
    1. "Enhanced Encryption" (recommended for general use)
        - **Value**: `ZOOM_ENCRYPTION_TYPE_ENHANCED` (0)
        - Always available
    2. "End-to-End Encryption" (maximum security)
        - **Value**: `ZOOM_ENCRYPTION_TYPE_E2EE` (1)
        - Available only if instructor has E2E license
        - Disables: Waiting room, recording, cloud storage

**Disabled Scenarios**:

- User lacks E2E license
- Meeting is a webinar

**Default**: From `defaultencryptiontypeoption` config, or forced to ENHANCED if no E2E available.

---

##### Waiting Room

- **Type**: Checkbox
- **Label**: "Enable waiting room"
- **Effect**: Participants wait for host approval before entering meeting
- **Default**: `defaultwaitingroomoption` config
- **Disabled If**: Meeting is a webinar

**Use Case**: When you want to control exact join times or verify participant identities before admission.

---

##### Join Before Host

- **Type**: Checkbox
- **Label**: "Allow participants to join before host starts the meeting"
- **Effect**: Participants can enter and interact before host begins
- **Default**: `defaultjoinbeforehost` config
- **Disabled If**: Meeting is a webinar

**Use Case**: Drop-in office hours, flexible lab sessions, self-paced learning.

---

##### Require Authentication

- **Type**: Checkbox
- **Label**: "Require authentication to join meeting"
- **Effect**: Only authenticated Zoom users can join (must be logged into Zoom account)
- **Default**: `defaultauthusersoption` config

**Security Level**: Highest. Prevents drive-by participants.

---

##### Show Security Options

- **Type**: Checkbox
- **Label**: "Show security options on course page"
- **Effect**: If checked, displays security settings when participants view activity
- **Default**: `defaultshowsecurity` config

---

#### SECTION: Media (Audio/Video Settings)

##### Host Video

- **Type**: Radio group (On/Off)
- **Default**: `defaulthostvideo` config
- **Disabled If**: Meeting is a webinar
- **Effect**: Host's webcam status when meeting starts

---

##### Participant Video

- **Type**: Radio group (On/Off)
- **Default**: `defaultparticipantsvideo` config
- **Disabled If**: Meeting is a webinar
- **Effect**: Participants' webcam status when they join

**Note**: Participants can always toggle their own video regardless of this setting.

---

##### Audio Type

- **Type**: Radio group (3 options)

- **Options**:

    1. "Telephony Only" - PSTN/phone dial-in only
        - **Value**: `ZOOM_AUDIO_TELEPHONY` (1)
    2. "VoIP Only" - Internet audio (Zoom client) only
        - **Value**: `ZOOM_AUDIO_VOIP` (2)
    3. "Both" - Both telephony and VoIP available
        - **Value**: `ZOOM_AUDIO_BOTH` (3)

- **Default**: `defaultaudiooption` config (typically "Both")

**Recommendation**: "Both" for accessibility (participants without good internet can phone in).

---

##### Mute Participants Upon Entry

- **Type**: Checkbox
- **Label**: "Mute all participants when they join"
- **Default**: `defaultmuteuponentryoption` config
- **Effect**: New joiners have microphone disabled (can unmute themselves)

**Use Case**: Large lectures to minimize background noise; instructor can unmute specific participants.

---

##### Auto Recording

**Visible Only If**: `allowrecordingchangeoption` = 1 (admin setting)

- **Type**: Select dropdown
- **Options**:
    - "None" - No automatic recording
        - **Value**: `ZOOM_AUTORECORDING_NONE` (0)
    - "Local" - Record to instructor's computer
        - **Value**: `ZOOM_AUTORECORDING_LOCAL` (1)
    - "Cloud" - Record to Zoom cloud storage
        - **Value**: `ZOOM_AUTORECORDING_CLOUD` (2)

**Availability Depends On**:

- Zoom account type (Pro, Business, Education)
- Instructor's license level
- Zoom account settings

**Default**:

- If admin config = `ZOOM_AUTORECORDING_USERDEFAULT`: Uses instructor's Zoom account default
- Otherwise: Uses value from admin config

---

##### Show Media Options

- **Type**: Checkbox
- **Label**: "Show media options on course page"
- **Effect**: If checked, displays audio/video settings when participants view activity
- **Default**: `defaultshowmedia` config

---

#### SECTION: Host (Hosting and Scheduling)

##### Alternative Hosts

**Shown If**: `showalternativehosts` ≠ DISABLE

**Variant A: Text Input Field**

If `ZOOM_ALTERNATIVEHOSTS_INPUTFIELD`:

- **Type**: Text input (64 character width)
- **Format Expected**: Email addresses comma-separated
- **Example**: "alice@university.edu,bob@university.edu"
- **Validation**: Performed server-side during form submission

---

**Variant B: Autocomplete User Picker**

If `ZOOM_ALTERNATIVEHOSTS_PICKER`:

- **Type**: Multi-select autocomplete widget
- **Options Source**: Moodle users with `mod/zoom:addinstance` capability
- **Placeholder**: "Select alternative hosts..."
- **Multiselect**: Hold Ctrl/Cmd to select multiple users

**After Save**: Selected values converted to comma-separated email string and stored in database.

---

##### Schedule For (Advanced: Schedule on Behalf)

**Shown If**: `showschedulingprivilege` ≠ DISABLE AND instructor has scheduling privilege on Zoom account

- **Type**: Select dropdown
- **Options**: List of Zoom users this instructor can schedule for
- **Format**: Email → Full Name (from Moodle)
- **Default**: Instructor's own email (lowercase)
- **Disabled**: During edit if "Change the meeting host" checkbox is unchecked

**Advanced Use**: Department administrator scheduling on behalf of individual instructors.

---

##### Change Host (Edit Only)

**Visible Only During**: Edit of existing meeting

- **Type**: Checkbox
- **Label**: "Change the meeting host"
- **Effect**:
    - Unchecked → "Schedule For" field is read-only (grayed out)
    - Checked → "Schedule For" field is editable
    - Prevents accidental host changes

---

#### SECTION: Recording (Playback Options)

**Visible Only If**: `viewrecordings` config is enabled

##### Recordings Visible Default

- **Type**: Checkbox
- **Label**: "Allow participants to view cloud recordings"
- **Default**: 1 (checked)
- **Effect**: After meeting, cloud recordings visible to course participants via "Recordings" section

**Recommendation**: Enable for asynchronous learning (students review lectures).

---

#### Standard Moodle Elements

##### Grading Section

- **Grade Scale**: Select grading method

    - None (no grade)
    - Numeric scale (e.g., 0-100)
    - Rubric
    - Letter grade
    - Other custom scales

- **Grading Method**:

    - "Entry" - Give credit if student joins
    - "Period" - Grade based on attendance duration

**Storage**: Grade appears in Gradebook and affects course total.

---

##### Completion Tracking

- **Checkbox**: Track completion when activity completed
- **Options**:
    - Require viewing activity
    - Require minimum grade
    - Require participation/attendance

---

##### Availability Restrictions

- **Restrict Access**: Set prerequisites, date/time availability
- **Example**: "Available only after Quiz 1 completion" or "Only from Dec 1-15"

---

##### Standard Buttons

- **Save and return to course** - Save changes, return to course page
- **Save and display** - Save changes, show meeting view
- **Cancel** - Discard changes, exit form