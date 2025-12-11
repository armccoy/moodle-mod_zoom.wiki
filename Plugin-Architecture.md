## Plugin Architecture

### File Structure

```
mod_zoom/
├── classes/
│   ├── task/
│   │   ├── get_meeting_reports.php       # Scheduled task - sync reports
│   │   ├── update_tracking_fields.php    # Update custom fields
│   │   └── upload_user_avatars.php       # Sync user profile pictures
│   ├── event/
│   │   ├── course_module_created.php     # When activity created
│   │   ├── course_module_deleted.php     # When activity deleted
│   │   └── user_deleted.php              # When user deleted
│   ├── form/
│   │   └── alternative_hosts.php         # Alternative hosts form
│   ├── local/
│   │   ├── dto/                          # Data Transfer Objects
│   │   │   ├── zoom_meeting.php
│   │   │   ├── zoom_meeting_details.php
│   │   │   └── zoom_user.php
│   │   ├── service/                      # Business Logic Services
│   │   │   ├── alternative_hosts_service.php
│   │   │   ├── break_rooms_service.php
│   │   │   ├── grading_service.php
│   │   │   ├── meeting_helper.php
│   │   │   ├── meeting_service.php
│   │   │   └── registrant_service.php
│   │   └── entity/
│   │       └── meeting_response.php
│   ├── webservice.php                    # Main Zoom API wrapper
│   ├── webservice_exception.php          # Custom exception
│   └── zoom_jwt.php                      # JWT handling (deprecated)
├── db/
│   ├── install.xml                       # Database schema definition
│   ├── upgrade.php                       # Version upgrades
│   ├── events.xml                        # Event definitions
│   ├── services.xml                      # Web services definitions
│   ├── log.php                           # Logging event types
│   └── access.php                        # Capability definitions
├── lang/
│   ├── en/
│   │   └── zoom.php                      # English strings
│   ├── es/
│   └── [other locales]
├── pix/
│   ├── icon.svg                          # Activity icon
│   └── [other images]
├── templates/
│   ├── form/
│   │   ├── breakoutrooms_rooms.mustache
│   │   └── [form templates]
│   ├── report/
│   │   └── participants.mustache
│   └── [other view templates]
├── cli/
│   ├── fix_missing_uuids.php             # CLI utilities
│   └── [other CLI scripts]
├── tests/
│   ├── behat/                            # Behat BDD scenarios
│   │   └── mod_zoom.feature
│   ├── externallib_test.php              # Webservice tests
│   ├── locallib_test.php                 # Function tests
│   └── [unit tests]
├── mod_form.php                          # Activity creation form (1200+ lines)
├── lib.php                               # Plugin hooks/API (400+ lines)
├── locallib.php                          # Local helper functions (600+ lines - legacy)
├── view.php                              # Activity view page (500+ lines)
├── view_course.php                       # Course view integration
├── version.php                           # Version & compatibility
├── settings.php                          # Admin settings page
└── README.md                             # Documentation
```

---

### Key Files Overview

#### mod_form.php (Activity Creation Form)

**Class**: `mod_zoom_mod_form extends moodleform_mod`

**Primary Methods**:

```php
public function definition() {
    // Builds entire form UI
    // Called on page load
    // Uses Moodle forms API to add elements
}

public function validation($data, $files) {
    // Server-side validation of submitted data
    // Returns array of errors
    // Called before save
}

public function definition_after_data() {
    // Post-processing after form elements created
    // Used for conditional visibility (hideIf, disabledIf)
}

public function data_postprocessing($data) {
    // Transforms data before database save
    // Converts UI data to storage format
    // Example: "1 hour 30 minutes" → 5400 seconds
}
```

**Key Responsibilities**:
- Render form with all activity settings
- Implement conditional UI logic (show/hide fields)
- Validate user input server-side
- Transform data for storage

---

#### lib.php (Plugin Hooks - 400+ lines)

**Moodle Hook Functions** (called by Moodle core):

```php
function zoom_add_instance($data, $mform) {
    // Called when NEW activity created
    // 1. Create meeting on Zoom via API
    // 2. Insert record in mdl_zoom
    // 3. Return instance ID
}

function zoom_update_instance($data, $mform) {
    // Called when activity MODIFIED
    // 1. Update meeting on Zoom
    // 2. Update mdl_zoom record
    // 3. Resync if recurrence changed
}

function zoom_delete_instance($id) {
    // Called when activity DELETED
    // 1. Delete meeting from Zoom
    // 2. Delete mdl_zoom record
    // 3. Clean up related tables
}

function zoom_user_outline($course, $user, $mod, $zoom) {
    // Show brief attendance info for user
    // Used in user profile / course overview
    // Returns: "Attended: 2 out of 3 meetings"
}

function zoom_user_complete($course, $user, $mod, $zoom) {
    // Show full attendance details
    // Used in detailed reports
    // Lists all join/leave times
}

function zoom_supports($feature) {
    // Declare what plugin supports
    // Features: FEATURE_GRADE_HAS_GRADE, FEATURE_COMPLETION_TRACKS_VIEWS, etc.
}

function zoom_get_view_actions() {
    // Define view actions for logging
    // Example: ["viewed"]
}

function zoom_get_post_actions() {
    // Define post actions for logging
    // Example: ["participated", "uploaded"]
}
```

---

#### webservice.php (Zoom API Wrapper - 800+ lines)

**Class**: `\mod_zoom\webservice`

**Static Method to Get Instance**:
```php
$ws = \mod_zoom\webservice::get_instance();
```

**Main API Methods**:

```php
// Authentication
public function check_scopes()                           // Verify OAuth scopes
public function get_access_token()                       // Get OAuth token

// User Operations
public function get_user($zoomuserid)                   // Get user info
public function get_user_settings($zoomuserid)          // User settings
public function get_schedule_for_users($zoomuserid)     // List schedulable users

// Meeting Operations
public function create_meeting($zoomuserid, $meeting_data)
public function get_meeting_info($meeting_id, $webinar = false)
public function update_meeting($zoomuserid, $meeting_id, $meeting_data)
public function delete_meeting($zoomuserid, $meeting_id)
public function get_meeting_occurrences($meeting_id)    // For recurring

// Registrant Operations (Participant Registration)
public function add_registrant($meeting_id, $email, $first_name, $last_name)
public function get_meeting_registrants($meeting_id)
public function delete_registrant($meeting_id, $registrant_id)

// Recording Operations
public function get_meeting_recordings($meeting_id)
public function delete_recording($recording_id)

// Report Operations (Attendance)
public function get_meeting_participants($meeting_id)   // Get attendee list
public function get_webinar_participants($meeting_id)   // Webinar attendees

// Internal helper methods
protected function get($endpoint, $params = [])         // HTTP GET
protected function post($endpoint, $payload)             // HTTP POST
protected function put($endpoint, $payload)              // HTTP PUT
protected function delete($endpoint)                     // HTTP DELETE
```

**API Request Flow**:

```
User calls: $ws->create_meeting($host_id, $data)
    ↓
Build endpoint: "/users/{$host_id}/meetings"
    ↓
Prepare payload: JSON with meeting settings
    ↓
Call: $this->post($endpoint, json_encode($payload))
    ↓
Inside post():
  1. Build full URL: https://zoom.us/v2/users/{host_id}/meetings
  2. Get OAuth token: $this->get_access_token()
  3. Send HTTP POST with auth header
  4. Receive response from Zoom API
    ↓
If success (200-201):
  Parse JSON response
  Return object with meeting details
    ↓
If error (400, 401, 403, 429, 500, etc):
  Throw webservice_exception
```

---

#### locallib.php (Helper Functions - 600+ lines)

**Legacy functions** (pre-OOP, still widely used):

```php
function zoom_get_instance_setup() {
    // Extracts zoom activity, course, module from request
    // Returns: [$course, $cm, $zoom]
}

function zoom_get_user_id($userid = null, $check_zoom_account = true) {
    // Gets Zoom user ID for Moodle user
    // Returns: string zoom_id or false
}

function zoom_get_user($zoomuserid) {
    // Fetches user info from Zoom API
    // Returns: stdClass with id, email, first_name, last_name
}

function zoom_get_meeting_security_settings($hostuserid = null) {
    // Gets security policy from Zoom account
    // Returns: settings for password requirements, etc.
}

function zoom_create_meeting($data) {
    // Factory: creates meeting object from form data
    // Prepares for Zoom API
}

function zoom_update_meeting($data) {
    // Updates existing meeting
    // Calls Zoom API
}

function zoom_delete_meeting($zoomid) {
    // Deletes meeting from Zoom
}

function zoom_get_meeting_reports($courseid = null) {
    // Retrieves attendance reports from mdl_zoom_meeting_participants
    // Returns: array of attendance records
}

function zoom_clean_tracking_fields() {
    // Extracts tracking fields from admin config
    // Returns: array of field_key => field_name
}
```