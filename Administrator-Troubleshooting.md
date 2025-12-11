## Administrator Troubleshooting

### Error: "No access token returned"

**Root Cause**:
- Credentials incorrect or missing
- Zoom app not active
- Network connectivity issue

**Resolution**:
1. Verify Account ID, Client ID, Client Secret in Moodle admin settings
2. Login to https://marketplace.zoom.us with Zoom account
3. Confirm app status is "Active"
4. If not, regenerate credentials
5. Test: Create test meeting in admin panel

---

### Error: "Access token is expired"

**Root Cause**:
- Server clock not synchronized with network time

**Resolution**:

```bash
# Check NTP status
ntpq -p

# If not running, start NTP service
systemctl restart ntp

# Force time sync
ntpdate -s pool.ntp.org

# Verify time matches Zoom
date  # Should match Zoom time within 1 minute
```

**Long-term**: Configure automatic NTP sync in system settings.

---

### Error: "Meeting not found on Zoom"

**Root Cause**:
- Meeting deleted from Zoom but Moodle retains record
- Meeting ID mismatch

**Resolution**:

**Option 1**: Delete and recreate activity
- Instructors may need to reset link in LMS

**Option 2**: Use "Recreate Meeting" button (if available)
- Preserves activity history

---

### Participants Showing as "Unknown User"

**Root Cause**:
- Participant registration not enabled
- No email mapping between Moodle and Zoom

**Resolution**:
1. Enable "Require registration" setting
2. Plugin automatically registers Moodle participants
3. Zoom receives email and name
4. Reports show correct identity