## APIs and Web Services

### Zoom REST API Endpoints Used

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/oauth/token` | Obtain OAuth access token |
| GET | `/users/{userId}` | Get user info |
| GET | `/users/{userId}/settings` | User settings (security policy) |
| GET | `/users/{userId}/meetings` | List user's meetings |
| POST | `/users/{userId}/meetings` | Create new meeting |
| GET | `/meetings/{meetingId}` | Get meeting details |
| PUT | `/meetings/{meetingId}` | Update meeting |
| DELETE | `/meetings/{meetingId}` | Delete meeting |
| GET | `/meetings/{meetingId}/occurrences` | Get recurring instances |
| POST | `/meetings/{meetingId}/registrants` | Add registrant |
| GET | `/meetings/{meetingId}/registrants` | List registrants |
| DELETE | `/meetings/{meetingId}/registrants/{registrantId}` | Remove registrant |
| GET | `/report/meetings/{meetingId}/participants` | Get attendance report |
| GET | `/report/webinars/{webinarId}/participants` | Webinar attendance |
| GET | `/recordings` | List account recordings |
| GET | `/recordings/{recordingId}` | Recording details |

---

### Moodle Web Services

**Plugin does not expose web services by default** (would require `db/services.xml` configuration).

To enable:

**File**: `db/services.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<MOODLEWEB>
  <FUNCTION name="mod_zoom_get_meetings">
    <DESCRIPTION>Get list of Zoom meetings in a course</DESCRIPTION>
    <TYPE>read</TYPE>
    <AJAX>true</AJAX>
    <PARAMETERS>
      <PARAMETER name="courseid" paramtype="INT" required="true" />
    </PARAMETERS>
    <RETURNS>
      <MULTIPLE>
        <SINGLE type="struct">
          <KEY name="id" type="INT" description="Meeting ID" />
          <KEY name="name" type="CHAR" description="Meeting name" />
          <KEY name="start_time" type="INT" description="Unix timestamp" />
        </SINGLE>
      </MULTIPLE>
    </RETURNS>
  </FUNCTION>
</MOODLEWEB>
```