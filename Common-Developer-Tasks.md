## Common Developer Tasks

### Running Grunt Tasks

When adding, modifying, or removing JavaScript in mod_zoom, you will need to run Moodle's included Grunt tasks to prevent
the automated checks from failing. Here are the steps:
1. If you haven't yet, download the version of Moodle you want to build against.
2. If you haven't yet, add the plugin to the appropriate directory in Moodle, such as `mod/zoom`.
3. Make sure you are using the correct version of Node.js by running `nvm use`.
4. Make sure you are using the current version of the node modules by running `npm install`.
5. Rebuild the JavaScript files using `npx grunt amd --max-lint-warnings=0`.

---

### Debug Token Issues

```php
// In any plugin method:
$ws = \mod_zoom\webservice::get_instance();

try {
    $token = $ws->get_access_token();
    error_log("Token obtained: " . substr($token, 0, 50) . "...");
    error_log("Token length: " . strlen($token));
} catch (\Exception $e) {
    error_log("Token error: " . $e->getMessage());
}
```

---

### Inspect Database

```php
global $DB;

// Get meeting with participant count
$sql = "SELECT z.*, COUNT(p.id) as participant_count 
        FROM {zoom} z 
        LEFT JOIN {zoom_meeting_participants} p ON z.id = p.zoom_id 
        WHERE z.course = ? 
        GROUP BY z.id";

$meetings = $DB->get_records_sql($sql, [$courseid]);

foreach ($meetings as $meeting) {
    error_log("Meeting: {$meeting->name} - Participants: {$meeting->participant_count}");
}
```

---

### Manual Recording Sync

```php
// Force sync of a specific meeting
$meetingid = 95832937203;

$ws = \mod_zoom\webservice::get_instance();
$participants = $ws->get_meeting_participants($meetingid);

// Process participants...
foreach ($participants as $participant) {
    error_log("Participant: {$participant->name} ({$participant->email}) - Duration: {$participant->duration}");
}
```