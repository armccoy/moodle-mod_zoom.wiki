## Extension Points

### Custom Events

Create observer for custom hook:

**File**: `classes/event/meeting_started.php`

```php
namespace mod_zoom\event;

class meeting_started extends \core\event\base {
    protected function init() {
        $this->data['crud'] = 'u';
        $this->data['edulevel'] = self::LEVEL_PARTICIPATING;
        $this->data['objecttable'] = 'zoom';
    }
    
    public static function get_name() {
        return get_string('event_meeting_started', 'mod_zoom');
    }
    
    public function get_description() {
        return "Meeting {$this->data['objectid']} started at {$this->data['other']['start_time']}";
    }
}
```

**Register Event**: `db/events.xml`

```xml
<HANDLERS>
  <HANDLER name="my_handler" 
           class="mod_zoom\observer" 
           method="on_meeting_started" />
</HANDLERS>
```

**Implement Observer**: `classes/observer.php`

```php
namespace mod_zoom;

class observer {
    public static function on_meeting_started($event) {
        $zoom_id = $event->objectid;
        // Custom logic here
        error_log("Meeting $zoom_id started");
    }
}
```

---

### Modifying API Behavior

**Extend webservice.php**:

```php
// In plugin subclass or override
class my_custom_webservice extends \mod_zoom\webservice {
    
    public function create_meeting($zoomuserid, $meeting_data) {
        // Add custom field before creation
        $meeting_data['custom_property'] = 'my_value';
        
        // Call parent
        return parent::create_meeting($zoomuserid, $meeting_data);
    }
}
```

---

### Custom Scheduled Tasks

Create new task: `classes/task/my_task.php`

```php
namespace mod_zoom\task;

class my_task extends \core\task\scheduled_task {
    public function get_name() {
        return get_string('my_task_name', 'mod_zoom');
    }
    
    public function execute() {
        // Custom processing
        global $DB;
        
        $meetings = $DB->get_records('zoom');
        foreach ($meetings as $meeting) {
            // Process each meeting
        }
        
        return true;
    }
}
```

**Register**: `db/tasks.xml`

```xml
<TASKS>
  <TASK class="\mod_zoom\task\my_task">
    <MINUTE>*/5</MINUTE>
    <HOUR>*</HOUR>
    <DAY>*</DAY>
    <DAYOFWEEK>*</DAYOFWEEK>
    <MONTH>*</MONTH>
  </TASK>
</TASKS>
```