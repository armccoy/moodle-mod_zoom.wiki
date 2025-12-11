## Introduction and Prerequisites

### What is the Zoom Plugin for Moodle?

The `mod_zoom` plugin integrates Zoom directly into Moodle, enabling instructors to:

- Create Zoom meetings as activities within a course
- Schedule one-off or recurring meetings
- Manage cloud recordings
- Track attendance through Zoom reports
- Configure security options (password, waiting room, authentication)
- Create breakout rooms for group activities
- Assign grades based on attendance

### Technical Prerequisites

1. **Zoom Business/Education/Enterprise Account**

    - Plugin requires Zoom account with API access
    - Education/Business accounts recommended
    - Pro Zoom accounts have limitations on advanced features

2. **Server-to-Server OAuth App on Zoom**

    - Access Zoom App Marketplace (https://marketplace.zoom.us)
    - Create app type "Server-to-Server OAuth"
    - Generate Client ID, Client Secret, Account ID
    - Note: JWT authentication deprecated as of June 2023

3. **Required Zoom Scopes (Granular Permissions)**

   **Minimum Required:**

    - `meeting:read:meeting:admin` - Read meeting details
    - `meeting:read:invitation:admin` - Read meeting invitations
    - `meeting:delete:meeting:admin` - Delete meetings
    - `meeting:update:meeting:admin` - Update meetings
    - `meeting:write:meeting:admin` - Create meetings
    - `user:read:list_schedulers:admin` - List schedulers
    - `user:read:settings:admin` - Read user settings
    - `user:read:user:admin` - Read user info

   **Optional (Advanced Features):**

    - `meeting:read:list_registrants:admin` - Participant registration
    - `report:read:list_meeting_participants:admin` - Meeting reports
    - `report:read:list_webinar_participants:admin` - Webinar reports
    - `cloud_recording:read:list_recording_files:admin` - Cloud recordings
    - `dashboard:read:list_meeting_participants:admin` - Dashboard data

4. **Server Time Synchronization**

    - Moodle server clock must be synchronized with NTP
    - OAuth uses JWT tokens with timestamps
    - Time offset > 5 minutes causes "Access token is expired" errors

### Plugin Installation

1. Download plugin from GitHub repository
2. Extract to `/mod/zoom` on Moodle server
3. Login as Administrator
4. Navigate to **Administration > Notifications**
5. Plugin will be recognized and installed automatically
6. Configure global settings