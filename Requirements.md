# Functional and Non-Functional Requirements
 
## Non-Functional Requirements
 
### Usability
The interface is designed so that any new graduate can complete the full sign-up and
onboarding process independently, without guidance or training, within 20–30 minutes
(accounting for the detailed 4-step profile form), ensuring accessibility for all members
regardless of technical background. The visual design uses a warm rose-mauve color scheme
(deep rose, cream, and plum tones with Cormorant Garamond and DM Sans typography),
consistent with the "professional but human — LinkedIn but actually cozy" design direction,
with full RTL/LTR support for Hebrew, English, and Arabic.
 
### Performance
The web-based system handles up to 700 concurrent users with all pages loading within 2
seconds on standard broadband connections (minimum 10 Mbps) and search results returning
within 1 second, ensuring efficient operation during high-traffic periods such as community
announcements or onboarding waves.
 
### Security & Privacy
All personal data is protected through Firebase Authentication, which securely hashes and
stores passwords (minimum 8 characters) and issues session tokens, combined with
permission-based access control that prevents graduates from accessing admin functions
unless explicitly granted. Admin actions are automatically logged in the activity log,
recording sensitive actions including data imports, permission grants, user edits, and
content moderation, each with a timestamp and actor ID for audit purposes.
 
### Maintainability
The web application is built in React with clearly separated components by feature area
(authentication, profile, community feed, messaging, help requests, admin), so that new
features can be added and bugs fixed without breaking existing functionality. Firestore
collections are similarly separated by purpose (`users`, `posts`, `conversations`,
`helpRequests`, `notifications`, `reports`, `activityLogs`), reducing future development
time and minimizing risk when extending the platform.
 
---
 
## Functional Requirements
 
### User Authentication & Roles
The web application supports two access levels — Graduate and Admin — through Firebase
Authentication, with sign-in available via email/password or Google OAuth and email
verification via a one-time 6-digit code. Admin access is not a simple on/off role: admins
are granted a specific combination of seven permissions (`canManageUsers`,
`canManageContent`, `canViewLogs`, `canManageAdmins`, `canViewStats`,
`canSendAnnouncements`, `canExportData`), and the system checks these permissions before
allowing any admin action, so a graduate cannot reach admin-only features even through a
direct URL.
 
### Profile Creation & Management
Graduates complete a structured 4-step onboarding form upon sign-up: (1) Personal —
name, phone, email, birth date, region, religious identity, ethnicity; (2) Education &
Work — campus, degree, employment sector, role; (3) Mutual Help — help areas, mentoring
preference; (4) Social — LinkedIn/Instagram/Facebook, tagline, bio. Graduates can edit
their own profile at any time after submission, including their avatar with an in-app
crop/rotate tool. All profile data is stored in a centralized Firestore `users` collection,
searchable by other members once the profile is email-verified.
 
### Member Search & Connection
Graduates can search the member directory using keyword and filter options (profession or
help area, region), displayed as cards or a table showing each member's name, avatar,
profession, region, and online status. From a member's profile, a graduate can start a
direct message conversation, send a structured help request, or connect with that member to
build their network — all handled within the platform rather than through external apps.
 
### Help Requests & Direct Messaging
Graduates can send a help request to another member describing what assistance they need;
the recipient gets a notification and an interactive in-chat prompt to accept or decline.
Accepted requests automatically open a direct message conversation. The built-in messaging
system supports text and image messages, message editing (within 5 minutes of sending),
soft deletion, emoji reactions, and threaded replies, so all communication stays inside the
platform.
 
### Community Feed
Graduates can publish posts (optionally with an image) to a shared community feed, like and
comment on others' posts, translate post text to their own language, and repost content with
optional commentary. Members can report posts or comments they consider inappropriate,
which queues the content for admin review.
 
### Admin Management & Insights
Admins with the relevant permissions can bulk-import member data from Excel files (`.xlsx`
format, with validation for required fields and duplicate-email checks), manually edit or
delete individual graduate profiles, grant or revoke admin access and adjust permission sets
for other admins, moderate community content (pin posts, resolve or dismiss reports, delete
posts/comments), manage the home dashboard's announcement slideshow, and access a real-time
statistics dashboard showing metrics including total members, online members, verified
members, new registrations this week, total posts, and top professions/regions.