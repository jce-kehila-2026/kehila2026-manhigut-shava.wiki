# BogrotNet (Manhigut Shava) — Test Plan
 
---
 
# 1. Scope
 
This test plan verifies the main features of the BogrotNet platform, based on the system's
21 core use cases. Covered areas: dashboard/notifications, community feed (posts, comments,
likes, reports), messaging, member search, help requests, profiles, connections, and admin
tools (users, permissions, moderation, slideshow, Excel export/import).
 
### Out of Scope
- Login and authentication (sign-up, Google sign-in, OTP, password reset)
- Server deployment configuration
- Admin infrastructure setup
---
 
# 2. Test Strategy
 
| Testing Type | Method |
|---|---|
| Functional Testing | Black-box |
| Integration Testing | Black-box + White-box |
| System Testing | Black-box |
| Regression Testing | Automated where possible |
 
Testing will be performed before deployment and after completion of all major modules.
 
---
 
# 3. Roles & Responsibilities
 
| Role | Responsibility |
|---|---|
| Developers | Unit and integration testing |
| QA/Testers | Functional and system testing |
| Project Team | Review and approve results |
 
---
 
# 4. Environment
 
- Browsers: Chrome, Firefox, Safari
- Operating Systems: Windows, macOS
- Database: Firebase Firestore (users, posts, conversations, helpRequests, notifications, reports)
- File Storage: Firebase Storage (avatars, post images, slideshow banners)
- Stable internet connection required
---
 
# 5. Risks & Mitigation
 
| Risk | Mitigation |
|---|---|
| Invalid profile or post data | Input validation on forms |
| Missing notifications | Notification testing across key actions |
| Broken feed ordering | Sorting and pinned-post tests |
| Data not saved correctly | Database verification after writes |
| Admin permission leaks | Permission-gated action tests |
| Bad data from Excel import | Row-level validation tests |
 
---
 
# 6. Test Cases
 
| Test ID | Test Description | Pre-Condition | Test Steps | Test Data | Expected Results | Actual Results | Pass/Fail |
|---|---|---|---|---|---|---|---|
| TC-001 | Dashboard shows pending help requests | User has 1+ pending requests | Open Home dashboard | N/A | Pending requests are listed | — | — |
| TC-002 | Notification bell shows unread count and marks read on click | User has unread notifications | Click bell, click a notification | N/A | Badge shows count; clicking marks it read and navigates | — | — |
| TC-003 | User can publish a valid post | User logged in | Write post text, click Post | "Looking for AI internship opportunities" | Post appears at the top of the feed | — | — |
| TC-004 | Empty posts cannot be published | User on feed page | Click Post with no text/image | Empty text | Validation error appears | — | — |
| TC-005 | Pinned posts appear above regular posts | 1 pinned + 1 regular post exist | Open feed | N/A | Pinned post is shown first | — | — |
| TC-006 | Post author can edit and delete their own post | User is post author | Edit text and save; then delete and confirm | Updated text | Post updates correctly; delete removes post + comments | — | — |
| TC-007 | User can comment on a post; empty comments are blocked | Post exists | Submit a comment; then submit empty | "Congrats!" / Empty | Comment is added and author notified; empty submission errors | — | — |
| TC-008 | Liking/unliking a post updates the count correctly | Post exists, not yet liked | Click like, then click again | N/A | Like count increments then decrements; author notified only on like | — | — |
| TC-009 | User can report a post; duplicate reports are blocked | Post exists | Report with a reason; report again | Reason: "Inappropriate" | First report saves as pending; second shows "already reported" | — | — |
| TC-010 | Starting a conversation and sending a message works | Recipient is a registered member | Click Message, send text | "Hi, how are you?" | Conversation opens; message appears; recipient's unread count increments | — | — |
| TC-011 | Empty messages cannot be sent | Conversation open | Click send with no text | Empty text | Send is blocked | — | — |
| TC-012 | Sender can edit (within 5 min) and delete a message | Message sent recently | Edit text and save; then delete and confirm | Updated text | Message shows "(edited)"; deleted message shows placeholder for both users | — | — |
| TC-013 | Member search returns correct results | Members with varied professions exist | Search by keyword | "Software Engineer" | Matching members shown; no-match search shows "No members found" | — | — |
| TC-014 | Help request can be sent, accepted, and declined | No pending request exists | Send a request; recipient accepts on one, declines another | "Need internship advice" | Status updates to accepted/declined; both parties notified appropriately | — | — |
| TC-015 | Help request history shows correct sent/received status | User has sent and received requests | Open Help Requests tab | N/A | "My Requests" and "Received Requests" show correct status each | — | — |
| TC-016 | User can edit their profile; invalid data is rejected | User profile exists | Update profession field and save; then enter invalid phone | "Software Engineering Student" / "abc123" | Valid update saves successfully; invalid phone shows a validation error | — | — |
| TC-017 | Avatar upload, crop, and save updates the photo everywhere | User on Profile page | Select image, crop, save | Valid JPG/PNG | New avatar shows on profile, feed, and search | — | — |
| TC-018 | Connecting and disconnecting updates both users' counts | Two members not connected | Click Connect, then click again to disconnect | N/A | Network count increments then decrements for both users | — | — |
| TC-019 | Admin dashboard shows accurate platform statistics | Admin has `canViewStats` | Open Admin Dashboard | N/A | Member, post, and conversation counts are accurate | — | — |
| TC-020 | Admin can edit and delete a user account | Admin has `canManageUsers` | Edit a user field and save; then delete a different user | Updated phone number | Edit saves correctly; delete removes the account from Auth + Firestore | — | — |
| TC-021 | Granting admin access sets the selected permissions correctly | Admin has `canManageAdmins`; target is a regular member | Promote user, select permissions, confirm | Permissions: `canManageContent`, `canViewStats` | `isAdmin=true` and permissions match selection | — | — |
| TC-022 | Revoking the last remaining admin shows a warning | Target is the only admin | Click Revoke Admin | N/A | System warns the platform would have no admin | — | — |
| TC-023 | Admin can pin/unpin a post and resolve a report | Admin has `canManageContent`; post and report exist | Pin a post; resolve a pending report | N/A | Post moves to top of feed; report status updates to "resolved" | — | — |
| TC-024 | Admin can export members to Excel with selected fields | Admin has `canExportData`; members exist | Select fields, click Export | Fields: name, email, region | `.xlsx` downloads with one row per member, only selected columns | — | — |
| TC-025 | Excel import creates valid records and skips duplicates | Admin has `canManageUsers`; file has 1 valid + 1 duplicate row | Upload the file | Mixed valid/duplicate rows | Valid row creates a profile; duplicate row is skipped, not overwritten | — | — |
 
---
 
# 7. Pass/Fail Criteria
- All critical features must function correctly
- No major validation failures allowed
- Notifications, feed updates, and chat updates must work correctly
- Invalid data must be rejected
- Admin actions must be correctly scoped to the actor's permissions
---
 
# 8. Regression Testing
All tests will be rerun whenever major changes are made to:
- Feed system (posts, comments, likes, reports)
- Messaging system
- Notification service
- Profile structure
- Help request workflow
- Admin permission system
- Firestore database schema