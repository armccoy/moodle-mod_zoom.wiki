## Global Administrative Configuration

### Accessing Global Settings

**Path**: Administration Site > Plugins > Activity modules > Zoom meeting

### Critical Settings

#### Zoom Authentication (REQUIRED)

**Server-to-Server OAuth (RECOMMENDED)**

Configuration fields:

- **Zoom Account ID** (`mod_zoom|accountid`) - From Marketplace
- **Zoom Client ID** (`mod_zoom|clientid`) - From Marketplace
- **Zoom Client Secret** (`mod_zoom|clientsecret`) - **KEEP PRIVATE AND SECURE**

Steps to obtain credentials:

1. Visit https://marketplace.zoom.us
2. Sign in with Zoom account
3. Create "Server-to-Server OAuth" app
4. Copy Account ID, Client ID, Client Secret
5. Paste into Moodle admin settings
6. Save configuration

---

#### Webinar Support

**Setting**: `showwebinars`

Options:

- **DISABLE** (0): Don't show webinar option
- **SHOW_ONLY_IF_LICENSE** (1): Show only if user has webinar license
- **ALWAYS_SHOW** (2): Always display webinar option

**Recommendation**: Use `SHOW_ONLY_IF_LICENSE` for institutional flexibility

---

#### Encryption Type

**Setting**: `showencryptiontype`

Options:

- **DISABLE** (0): Use default (Enhanced)
- **SHOW_ONLY_IF_POSSIBLE** (1): Show E2E only if supported
- **ALWAYS_SHOW** (2): Display all encryption options

Default encryption:

- **ENHANCED** (0): Standard encryption (recommended)
- **E2EE** (1): End-to-End Encryption (requires Zoom license)

---

#### Participant Registration

**Setting**: `defaultregistration`

Options:

- **REGISTRATION_OFF** (0): No registration required
- **REGISTRATION_AUTOMATIC** (1): Automatic registration with Moodle data

When enabled: Participant email/name from Moodle automatically passed to Zoom for unique identification in reports.

---

#### Instructor Default Values

These preset values appear when instructors create new meetings:

- `defaultrecurring` - Recurring meetings enabled by default (0=No, 1=Yes)
- `defaultshowschedule` - Display meeting schedule on course page (0=No, 1=Yes)
- `defaultwaitingroomoption` - Enable waiting room (0=No, 1=Yes)
- `defaultjoinbeforehost` - Allow participants to join before host starts (0=No, 1=Yes)
- `defaultauthusersoption` - Require authentication (0=No, 1=Yes)
- `defaulthostvideo` - Host video enabled by default (0=Off, 1=On)
- `defaultparticipantsvideo` - Participant video enabled (0=Off, 1=On)
- `defaultaudiooption` - Audio type (1=Telephony, 2=VoIP, 3=Both)
- `defaultmuteuponentryoption` - Mute on entry (0=No, 1=Yes)
- `defaultshowmedia` - Display media options on course page (0=No, 1=Yes)
- `defaultencryptiontypeoption` - Default encryption type (0=Enhanced, 1=E2EE)
- `viewrecordings` - Allow viewing of cloud recordings (0=No, 1=Yes)
- `recordingoption` - Recording type (0=None, 1=Local, 2=Cloud, 3=UserDefault)

---

#### Alternative Hosts

**Setting**: `showalternativehosts`

Options:

- **DISABLE** (0): Don't allow alternative hosts
- **INPUT_FIELD** (1): Text input field for email addresses
- **PICKER** (2): User picker/autocomplete

Alternative hosts are users who can take over the meeting if the primary host is unavailable.

**Use Case**: If main instructor is unavailable, co-instructor can host the meeting.

---

#### Scheduling Privilege

**Setting**: `showschedulingprivilege`

Options:

- **DISABLE** (0): Don't show
- **SHOW_ONLY_IF_POSSIBLE** (1): Show if available on instructor's Zoom account

Allows instructors to schedule meetings on behalf of other Zoom users (e.g., department administrators).