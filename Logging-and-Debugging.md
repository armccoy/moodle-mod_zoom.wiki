## Logging and Debugging

### Moodle Logging

Plugin uses standard Moodle event-based logging:

**Logged Events**:
```php
\mod_zoom\event\meeting_created
\mod_zoom\event\meeting_updated
\mod_zoom\event\meeting_deleted
\mod_zoom\event\meeting_joined
```

**Access Logs**:
- Table: `mdl_logstore_standard_log`
- Query:
```sql
SELECT * FROM mdl_logstore_standard_log 
WHERE component = 'mod_zoom' 
ORDER BY timecreated DESC 
LIMIT 50;
```

---

### Admin Debugging

**Enable Debug Output**:

Admin > Development > Debugging

Select: "Developer"

```php
// In plugin code:
if (debugging('', DEBUG_DEVELOPER)) {
    debugging('My debug message', DEBUG_DEVELOPER);
}
```

**Check Output**:
- Browser console (F12)
- Server error log: `/var/log/apache2/error.log`

---

### API Request Debugging

**Add to webservice.php**:

```php
protected function post($endpoint, $payload) {
    // Log request
    if (defined('DEBUG_ZOOM_API') && DEBUG_ZOOM_API) {
        error_log("ZOOM POST: $endpoint");
        error_log("PAYLOAD: " . substr($payload, 0, 200));
    }
    
    // Make request...
    $response = $this->make_http_request(...);
    
    // Log response
    if (defined('DEBUG_ZOOM_API') && DEBUG_ZOOM_API) {
        error_log("RESPONSE: " . json_encode($response));
    }
    
    return $response;
}
```

**Enable**: Define in `config.php`:
```php
define('DEBUG_ZOOM_API', true);
```