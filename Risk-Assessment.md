# Risk Assessment and Management
 
## Overview
**BogrotNet (Manhigut Shava)** is a React + Firebase social platform that connects
alumnae of an Israeli women's leadership movement. It has a member directory, a community
feed, real-time direct messaging, a help-request/mentoring system, and an admin panel with
different permission levels.
 
The system stores sensitive personal data (religious identity, ethnicity, contact info,
birth dates), runs real-time messaging at scale, and gives admins increasing levels of
access. Because of this, we need a clear risk management plan to protect user trust, keep
data safe, and keep the system running smoothly.
 
---
 
## Objectives
- Identify risks that could affect how the platform works, how secure it is, and how many people use it
- Score each risk by how likely it is and how bad the impact would be
- Rank risks by severity
- Define how to reduce and monitor each risk
- Link every risk back to the specific use case(s) it affects
---
 
## Risk Evaluation Method
 
> **Risk Score = Probability (%) × Impact Value**
> A score of 140 or higher is High Priority
 
### Probability Scale
| Level | Range |
|-------|-------|
| Low | 10–29% |
| Medium | 30–59% |
| High | 60–79% |
 
### Impact Scale
| Level | Value | What it means |
|-------|-------|-------------|
| Low | 1 | Small annoyance, no real harm |
| Medium | 2 | A feature breaks or stops working well |
| High | 3 | A core part of the app is affected |
| Very High | 4 | Privacy, security, or the whole system is at risk |
 
---
 
## Use Cases Reference
 
| Code | Use Case |
|------|----------|
| UC1 | Registration (Email Sign-Up, Google Sign-In, Profile Completion, OTP Verification, Password Reset) |
| UC2 | Login |
| UC3 | Home Dashboard |
| UC4 | Notifications |
| UC5 | Posts (Create, View Feed, Edit, Delete, Translate, Repost) |
| UC6 | Comments (Add, Edit, Delete) |
| UC7 | Like a Post |
| UC8 | Report a Post or Comment |
| UC9 | Birthday Greeting |
| UC10 | Direct Messaging (Start, Send Text/Image, Edit, Delete, React, Reply) |
| UC11 | Search for Members |
| UC12 | Help Requests (Send, Respond, View History) |
| UC13 | Profiles (View Own/Other, Edit, Avatar, Birthday Wishes) |
| UC14 | Connect with a Member |
| UC15 | Admin Dashboard Statistics |
| UC16 | Manage Users (Admin: Search, Edit, Delete) |
| UC17 | Manage Admin Access (Grant, Edit, Revoke Permissions) |
| UC18 | View Activity Logs |
| UC19 | Moderate Content (Manage Table, Pin/Unpin, Resolve Reports) |
| UC20 | Manage Slideshow |
| UC21 | Export / Import Members (Excel) |
 
---
 
## Risk Register
 
| Rank | Code | Risk | Category | Cause | Use Cases | Probability | Impact | Score | Mitigation |
|------|------|------|----------|-------|-----------|-------------|--------|-------|------------|
| 1 | R1 | Personal data leaks (religion, ethnicity, contact info, birth date) | Technical | Firestore security rules are too loose; weak access control on the `users` data | UC1, UC13, UC16, UC21 | 45% | Very High (4) | 180 | Write Firestore security rules so only the profile owner and admins can read sensitive fields; test the rules in the Firebase console simulator before deploying |
| 2 | R4 | Low platform adoption — graduates keep using WhatsApp instead | Operational | Not enough reason to switch from familiar tools; chat and help features only work well if enough people join | All (esp. UC10, UC11, UC12) | 50% | High (3) | 150 | Ask the NGO to share the platform link in their existing WhatsApp groups at launch; make the value clear on the landing/sign-up page (searchable directory, structured help requests) |
| 2 | R5 | Scope creep — adding features beyond the 21 planned use cases | Project Management | Ongoing requests for new features (better chat, events, etc.) during development | All | 50% | High (3) | 150 | Keep a simple running list of "later" ideas instead of building them now; finish the 21 use cases first, then revisit extras if time allows |
| 4 | R2 | Admins get too much access or misuse their permissions | Technical | Permissions are granted too broadly, with no review process; nothing stops the last admin from losing access | UC17, UC18 | 35% | Very High (4) | 140 | Only check the permission boxes an admin actually needs when granting access; add a simple check in the revoke function that blocks removing the last remaining admin |
| 5 | R7 | Help requests go unanswered, which hurts the platform's main purpose | Operational | No requirement to respond; requests only go to one person, who might miss the chat prompt | UC10, UC12 | 45% | High (3) | 135 | Make sure the notification for a new help request is reliable and visible (badge + in-app alert); show "pending" requests clearly on the recipient's dashboard so it's hard to miss |
| 5 | R8 | Users leave out or fake profile info because of privacy concerns | Operational | Sensitive fields (religion, ethnicity) feel too personal to share; it's unclear who can see them | UC1, UC13 | 45% | High (3) | 135 | Mark religion/ethnicity fields as optional in the sign-up form; add a short note explaining why the field exists and who can see it |
| 7 | R16 | Team members are too busy with coursework to keep up | Project Management | School deadlines compete with development time | All | 60% | Medium (2) | 120 | Break work into small GitHub issues so progress is visible even in short sessions; check in with each other briefly before exam periods to re-plan |
| 8 | R15 | The NGO changes its requirements mid-development | Project Management | Their needs evolve as they see the platform take shape | All | 35% | High (3) | 105 | Show the NGO contact a quick demo after each milestone so changes get caught early instead of late |
| 8 | R6 | Messaging slows down or breaks under heavy use | Technical | Firestore has limits on real-time updates; message data isn't indexed well enough for many users at once | UC10 | 35% | High (3) | 105 | Add Firestore indexes for the message queries Firebase flags as missing (the console links you straight to creating them); unsubscribe chat listeners when leaving a conversation to avoid leftover connections |
| 10 | R11 | Verification emails don't arrive (spam filters, delays) | Technical | Email delivery depends on a third party, with no backup option | UC1 | 30% | High (3) | 90 | Use Firebase Authentication's built-in email sending (already free and pre-configured) instead of a custom email service; add a "Resend Code" button with a short cooldown |
| 10 | R13 | Login or session errors lock people out | Technical | Firebase Auth sessions/tokens aren't handled carefully enough | UC2 | 30% | High (3) | 90 | Use Firebase's `onAuthStateChanged` listener in one place to track login status instead of checking it in multiple components; show a clear "please log in again" message on token expiry |
| 12 | R9 | Search results are slow or inaccurate | Technical | Missing indexes for filters like profession, region, or help area; too much filtering happens on the user's device | UC11 | 40% | Medium (2) | 80 | Add Firestore composite indexes for the filter combinations actually used in search; filter with Firestore queries instead of pulling everything and filtering in JavaScript |
| 13 | R14 | The system goes down (hosting or Firebase outage) | Technical | Everything depends on one Firebase project with no backup region | All | 25% | High (3) | 75 | Not much a single project can do about a Firebase-wide outage — note it as an accepted risk; periodically export Firestore data manually so there's a backup copy if something gets corrupted |
| 14 | R12 | Bulk member imports (Excel) bring in bad or duplicate data | Operational | Source spreadsheets aren't always formatted correctly; some edge cases aren't validated | UC21 | 35% | Medium (2) | 70 | Check each row for a valid name/email before importing and skip rows that fail; check the email against existing users before creating a new record |
| 15 | R10 | Firebase costs go higher than expected | Technical | Images (avatars, posts, slideshow) aren't optimized; reads and writes aren't capped | UC5, UC13, UC20 | 30% | Medium (2) | 60 | Resize/compress images in the browser before uploading (e.g. with a small JS library) so files stay small; turn on a Firebase budget alert so the team gets an email if usage spikes |
 
---
 
## Conclusion
 
The biggest risks are **personal data leaks (R1)**, **low adoption (R4)**, **scope creep
(R5)**, and **admin permission misuse (R2)**. These cover the parts of the platform where
trust matters most: the profile system, user adoption, and the admin permission system.
 
BogrotNet asks for some sensitive information that most alumni networks don't (religious
identity, ethnicity) and gives admins different levels of access. Most of the fixes for
this don't require extra tools or budget — they're things like tighter Firestore rules,
optional fields, and careful permission checks that can be built directly into the app.
 
**R1, R2, R4, and R5** are worth a quick check at each milestone — especially R1 and R2
before shipping any feature that touches the `users` or `adminPermissions` data.