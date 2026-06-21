# Privacy & Data Protection Policy
 
Our platform is designed as a secure space for the graduates of "The Movement for Equal
Leadership." Below are the core privacy mechanics and technical safeguards.
 
## 1. Profile Visibility
 
- **Verified members only:** A graduate's profile becomes visible in the member directory
  and search only after their email is verified — unverified accounts are hidden from
  other members.
- **Full profile, logged-in members:** Once verified, a graduate's full profile (name,
  avatar, tagline, bio, profession, region, social links, and any other fields they've
  filled in) is visible to other authenticated members — this is a member directory, not a
  gated contact-sharing system. Empty/unfilled fields simply don't display.
- **Sensitive fields:** Optional demographic fields (religious identity, ethnicity) are
  collected at sign-up. These are not currently restricted from other members' view at the
  field level, so graduates should be informed during onboarding that profile information is
  visible to the community, not private by default.
## 2. Communication Stays In-Platform
 
- Graduates connect with each other directly through built-in **direct messaging**, not by
  exchanging personal phone numbers or emails.
- The **help request system** lets a graduate ask another member for support; the recipient
  gets a notification with an in-app prompt to accept or decline. Accepting opens a direct
  message conversation — it does not "unlock" a separate hidden contact field, since contact
  information isn't hidden to begin with under the current design.
- Declining a help request ends the interaction with no message exchange and no further
  data shared.
## 3. User Roles & Access Control
 
- **Graduates** can search the directory, view other members' profiles, message, send help
  requests, and connect — they have no access to bulk member data or other admin tools.
- **Admins** are granted a specific combination of permissions (not a single all-or-nothing
  role), including the ability to manage users, moderate content, view activity logs, manage
  other admins, view statistics, send announcements, and export/import member data via
  Excel. Every admin action is checked against the admin's actual granted permissions, and
  sensitive actions (user edits, deletions, permission changes, imports) are recorded in an
  activity log with a timestamp and the acting admin's ID.
## 4. Technical Security Requirements
 
- **Authentication:** User accounts are secured through Firebase Authentication, which
  handles password hashing and session management — passwords are never stored or handled
  in plain text by our own code.
- **System Performance:** The system is designed to support up to 700 concurrent users
  without compromising data integrity.
- **Environment Safety:** All secrets and API keys are managed via environment variables to
  prevent accidental leaks in source control.
