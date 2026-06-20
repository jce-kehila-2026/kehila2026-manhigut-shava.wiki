# Use Case Templates (Compact)

**Format key:** Flow = numbered happy path. Alt = exception/branch cases. Result = postconditions.

---

## UC1: Registration (Email, Google, Profile Completion)

**Actors:** New/returning user (unauthenticated)

**1a. Email/Password Sign Up** — *Preconditions: no existing account, valid email*
- **Flow:** User fills a 4-step form (1) Personal: name, phone, email, birth date, region, religious identity, ethnicity → (2) Education/Work: campus, degree, employment sector, role → (3) Mutual Help: help areas, mentoring preference → (4) Social: LinkedIn/Instagram/Facebook, tagline, bio, terms agreement. On final submit, system validates all fields, creates the Firebase Auth account, stores the profile in Firestore, and sends a 6-digit OTP to the user's email.
- **Alt:** Missing required field → field highlighted, blocks advance. Email already registered → error, redirect to login. Terms not accepted → blocks submit. "Back" preserves entered data.
- **Result:** Auth account + Firestore profile created; user sent to email verification; profile hidden from search until verified.

**1b. Google Sign-In** — *Preconditions: valid Google account, pop-ups allowed*
- **Flow:** User clicks "Sign in with Google" → grants OAuth consent → system checks for an existing Firestore profile. Returning user → loads profile, goes to dashboard. New user → creates a basic profile from Google data (name, email, photo) and proceeds to **1c**.
- **Alt:** User cancels OAuth → returns to login. OAuth fails → error shown. Google email matches an existing email/password account → accounts are linked and merged login proceeds.
- **Result:** User authenticated; new users routed to profile completion.

**1c. Complete Profile After Google Sign-In** — *Precondition: basic Google profile exists, no full profile yet*
- **Flow:** System pre-fills name/email and shows the same 4-step form as **1a**. User completes and submits; data is saved to Firestore; user is sent to the dashboard.
- **Alt:** Optional fields skipped → partial profile saved, completion % shown as a dashboard nudge. Required field invalid → blocks submit.
- **Result:** Full profile exists; visible in directory and search.

**1d. Email Verification (OTP)**
- **Flow:** System emails a 6-digit OTP → user enters it and clicks Verify → system validates against the Firestore `otps` collection, sets `emailVerified=true`, deletes the OTP, redirects to dashboard.
- **Alt:** Wrong code → error, retry. Expired code → "Resend Code" offered. Email not received → resend generates a new OTP.
- **Result:** `emailVerified=true`; full platform access.

**1e. Password Reset** — *Precondition: registered account, access to inbox*
- **Flow:** User clicks "Forgot Password" → enters email → system emails a Firebase reset link → user opens link, sets a new password → system updates Firebase Auth → redirect to login.
- **Alt:** Email not found → error. Password fails the 8-character minimum → re-prompt. Link expired → user restarts.
- **Result:** Password updated; old password invalidated.

---

## UC2: Login

**Actor:** Registered user (unauthenticated)

- **Flow:** User enters email + password and clicks Log In → system validates against Firebase Auth, loads the Firestore profile, sets `isOnline=true` and updates `lastSeen`, redirects to dashboard.
- **Alt:** Wrong credentials → error, retry or reset password. No account found → prompt to sign up. Email unverified → notify user, offer to resend OTP (see **1d**).
- **Result:** User authenticated and on the dashboard.

---

## UC3: Home Dashboard

**Actor:** Authenticated graduate

- **Flow:** On login/navigation to Home, system loads profile + activity data and displays: quick-nav (Community, Messages, Search, Profile), profile-completion bar, up to 3 (desktop) / 2 (mobile) pending help requests, up to 4 suggested members, announcement slideshow, and birthday banner/upcoming-birthday indicator. First visit shows a tutorial popup; first login of session shows a welcome overlay.
- **Alt:** No pending requests → "No pending help requests." Profile 100% complete → nudge hidden. No slideshow images → section hidden. Return visit same session → no overlay repeat.
- **Result:** Graduate has an activity snapshot and can navigate anywhere from here.

---

## UC4: Notifications

**Actor:** Authenticated graduate

- **Flow:** Bell icon shows unread count → graduate opens the panel → system loads the 50 most recent notifications (newest first: event type, sender, timestamp) → clicking one navigates to the related content and marks it read.
- **Alt:** None exist → "You have no notifications." "Mark All Read" → all set read, badge resets. "Clear All" → all notification docs deleted.
- **Result:** Read state and badge count stay in sync; clicked items route to their content.

---

## UC5: Posts — Create, View Feed, Edit, Delete, Translate, Repost

**Actor:** Authenticated graduate (Edit/Delete: post author; Delete also available to Admin with `canManageContent`)

**5a. Create Post**
- **Flow:** Graduate types text in the community feed's post box, optionally attaches an image (uploaded to Firebase Storage), clicks Post → system validates (not empty, size limit), saves to Firestore `posts` (authorId, text, mediaUrls, createdAt, likesCount/commentCount/repostCount=0), logs `post`, shows it at the top of the feed.
- **Alt:** Empty post with no image → blocked. Image too large → error. Cancel → draft discarded.

**5b. View Community Feed**
- **Flow:** System loads posts newest-first, pinned posts (`isPinned=true`) on top, each card showing author, timestamp, text, media, like/comment/repost counts, and action buttons; infinite scroll loads more; comments can expand inline.
- **Alt:** No posts → "Be the first to post!" End of feed → "You've reached the end."

**5c. Edit Post** *(author only)*
- **Flow:** Author opens edit mode, changes text/media, clicks Save → system validates, updates Firestore, logs `post_edit`, refreshes the feed.
- **Alt:** Empty content → blocked. Cancel → discards changes.

**5d. Delete Post** *(author or admin)*
- **Flow:** User clicks Delete → confirms in dialog → system deletes the post and all comments in its subcollection, logs `post_delete` / `admin_delete_post`, removes it from the UI.
- **Alt:** Cancel → no deletion.

**5e. Translate Post**
- **Flow:** Graduate clicks Translate → text is sent to the Google Translate API and the translated version replaces the display, with a "Show original" toggle.
- **Alt:** API failure → error shown. Stored content in Firestore is never modified.

**5f. Repost/Share**
- **Flow:** Graduate clicks Repost, optionally adds commentary, confirms → system creates a new post referencing the original (`repostOf`), increments the original's `repostCount`, and displays both together in the feed.
- **Alt:** Cancel → no repost created.

**Result (all):** Feed content and counts stay accurate in Firestore; author/admin actions are logged where applicable.

---

## UC6: Comments — Add, Edit, Delete

**Actor:** Authenticated graduate (Edit: comment author; Delete: author or Admin with `canManageContent`)

- **Flow (Add):** Graduate opens a post's comment section, types text, submits → system validates (not empty), saves to the post's `comments` subcollection, increments `commentCount`, notifies the post author, displays the new comment.
- **Flow (Edit):** Author clicks the edit icon, modifies text, saves → system updates the text and sets `edited=true`; comment shows "(edited)".
- **Flow (Delete):** User clicks delete → confirms → system removes the comment doc, decrements `commentCount`; admin deletions are logged as `admin_delete_comment`.
- **Alt:** Empty comment/edit blocked with an error. Cancel restores prior state without saving.
- **Result:** Comment data and `commentCount` stay accurate in Firestore; post author is notified on new comments.

---

## UC7: Like a Post

**Actor:** Authenticated graduate

- **Flow:** Graduate clicks the like icon → system adds their ID to `likedBy`, increments `likesCount`, notifies the author, updates the icon state.
- **Alt:** Already liked (unlike) → ID removed, count decremented, no notification sent.
- **Result:** Like count and graduate's like state stay accurate; author notified only on a new like.

---

## UC8: Report a Post or Comment

**Actor:** Authenticated graduate

- **Flow:** Graduate clicks Report on content, selects a reason (spam, harassment, inappropriate, misinformation), submits → system saves a `reports` document (`status="pending"`) and confirms submission.
- **Alt:** Cancel → no report saved. Already reported by this user → "You have already reported this content."
- **Result:** Pending report awaits admin review.

---

## UC9: Birthday Greeting

**Actor:** Authenticated graduate

- **Flow:** System flags a member whose birthday is today with a balloon indicator → graduate clicks it → system records the wish in that member's `birthdayWishes` subcollection, notifies them, increments the wish badge, and confirms to the sender.
- **Alt:** Already wished today → icon shows sent state; repeat clicks have no effect.
- **Result:** Wish recorded once per day per sender; recipient notified.

---

## UC10: Direct Messaging — Start, Send Text/Image, Edit, Delete, React, Reply

**Actor:** Authenticated graduate (Edit/Delete: message sender)

**10a. Start a Conversation**
- **Flow:** Graduate clicks "Message" on a profile/card → system finds or creates a `direct` conversation between the two users → opens it in the Messages section.
- **Alt:** Cannot message oneself.

**10b. Send Text Message**
- **Flow:** Graduate types and sends → system validates (not empty), saves to the conversation's `messages` subcollection (senderId, text, createdAt, readBy=[], reactions={}), updates `lastMessage`, increments the recipient's unread count, sends a notification, logs `message`.
- **Alt:** Empty message blocked. Recipient already viewing the conversation → auto-marked read, no notification sent.

**10c. Send Image Message**
- **Flow:** Graduate attaches an image → system validates format/size, uploads to Firebase Storage, saves a message (`type="image"`, imageUrl), updates `lastMessage` and unread count.
- **Alt:** Invalid format or oversized file → error. File picker closed without selecting → no action.

**10d. Edit Message** *(within 5 minutes of sending)*
- **Flow:** Sender selects Edit, modifies text, saves → system updates the text and sets `edited=true`.
- **Alt:** Message older than 5 minutes → no Edit option shown. Cancel restores original text.

**10e. Delete Message (soft delete)**
- **Flow:** Sender selects Delete, confirms → system sets `deleted=true`; both participants see "[Message deleted]".
- **Alt:** Cancel → no deletion.

**10f. React to a Message**
- **Flow:** Graduate picks an emoji on a message → system adds their ID under that emoji in the message's `reactions` object; count displays beneath the message.
- **Alt:** Re-selecting the same emoji removes the reaction (toggle off); emoji disappears if no reactors remain.

**10g. Reply to a Message**
- **Flow:** Graduate selects Reply on a message, types a response, sends → system saves it with a `replyTo` reference; UI shows the quoted original above the reply.
- **Alt:** Reply canceled → preview bar dismissed, message reverts to normal.

**Result (all):** Conversation/message state, unread counts, and notifications stay accurate in Firestore.

---

## UC11: Search for Members

**Actor:** Authenticated graduate

- **Flow:** Graduate enters a keyword and/or filters (profession/help area, region) in the Members section → system queries Firestore and shows matching cards/rows (name, avatar, profession, region, online status); clicking a result opens the full profile.
- **Alt:** No matches → "No members found." No search term → all members shown, sorted by recent activity. Card/table toggle re-renders the same results.
- **Result:** Graduate can view, message, request help from, or connect with any matched member.

---

## UC12: Help Requests — Send, Respond, View History

**Actor:** Authenticated graduate

**12a. Send Help Request** — *Precondition: no existing pending request to this person*
- **Flow:** Graduate clicks "Send Help Request" on a member, adds an optional message, sends → system creates a `helpRequest` doc (`status="pending"`), notifies the recipient, opens/creates their DM conversation, and inserts an interactive `helpRequestPrompt` message with Accept/Decline.
- **Alt:** Cancel → no request created.

**12b. Respond to a Help Request**
- **Flow (Accept):** Recipient clicks Accept in the chat prompt → status set to `accepted`, `request_accepted` logged, an automatic "Hi, how can I help you?" reply is sent, requester notified.
- **Flow (Decline):** Status set to `declined`, `request_declined` logged, requester notified; no auto-message sent.
- **Alt:** Recipient hasn't responded yet → both buttons remain active indefinitely.

**12c. View My Help Requests**
- **Flow:** Graduate opens the Help Requests tab → system shows "My Requests" (sent) and "Received Requests" tabs, each listing the other party, date, and status.
- **Alt:** No requests in a tab → "No requests found."

**Result:** Help request status and notifications stay accurate across both participants.

---

## UC13: Profiles — View Own, View Other, Edit, Avatar, Birthday Wishes Tab

**Actor:** Authenticated graduate

**13a. View Own Profile**
- **Flow:** Graduate opens Profile → system shows all fields (avatar, name, tagline, bio, contact, region/city, education, social links, help areas, etc.), a completion % bar, and a Birthday Wishes tab; Edit Profile is available from here.
- **Alt:** Incomplete fields show placeholders and boost the completion nudge.

**13b. View Another Member's Profile**
- **Flow:** Graduate clicks a member's name/avatar anywhere in the app → system shows their public profile with Message / Send Help Request / Connect actions (→ **10a**, **12a**, **14**) and a Birthday Wishes tab.
- **Alt:** Partial profile → only filled fields shown.

**13c. Edit Own Profile**
- **Flow:** Graduate edits any field and clicks Save Changes → system validates, updates Firestore, logs `profile_update`, confirms success.
- **Alt:** Required field cleared → blocked with error. Email already in use → error. Cancel → reverts to last saved data.

**13d. Upload/Change Avatar**
- **Flow:** Graduate selects an image, crops/rotates it in-app, saves → system uploads to Firebase Storage and updates `photoURL` in Firestore; new avatar displays everywhere.
- **Alt:** Invalid format or oversized file → error. Cancel → avatar unchanged.

**13e. View Birthday Wishes Tab**
- **Flow:** Graduate opens the Birthday Wishes tab (own or another's profile) → system lists each wish (wisher name, message, date) from the `birthdayWishes` subcollection.
- **Alt:** None yet → "No birthday wishes yet."

**Result:** Profile data, avatar, and wish history stay accurate and visible per the rules above.

---

## UC14: Connect with a Member

**Actor:** Authenticated graduate

- **Flow:** Graduate clicks Connect on a profile/card → system creates a `networks` document and increments `networksCount` on both users; button shows a connected state.
- **Alt:** Already connected → button reads "Connected"; clicking again removes the connection and decrements both counts.
- **Result:** Connection status and counts stay accurate on both profiles.

---

## UC15: Admin Dashboard Statistics

**Actor:** Admin (`canViewStats`)

- **Flow:** Admin opens the Dashboard tab → system aggregates and displays: Total Members, Online Now, Verified Members, New This Week, Total Posts, Total Conversations, Total Admins, Top Professions/Cities/Regions, Top Ethnicities/Religions (admin-only), and Recent Members.
- **Alt:** No data for a metric → shows "0"/"N/A". Clicking a metric may drill down further.
- **Result:** Read-only snapshot of platform statistics.

---

## UC16: Manage Users (Admin) — Search, Edit, Delete

**Actor:** Admin (`canManageUsers`)

**16a. Search/View Users**
- **Flow:** Admin opens Manage Users → system lists all users (name, email, profession, city, admin badge, verification) in a searchable table that filters in real time.
- **Alt:** No matches → "No users found." Clear search → full list restored.

**16b. Edit User Profile**
- **Flow:** Admin clicks Edit on a row → modal pre-filled with current data → admin updates fields (name, phone, city, profession, bio, `isAdmin`) and saves → system validates, updates Firestore, logs `admin_edit_profile` (actor = admin ID).
- **Alt:** Required field cleared → blocked. Cancel → no changes saved.

**16c. Delete User Account** — *Admin cannot delete their own account*
- **Flow:** Admin clicks Delete, confirms in the dialog → system removes the Firebase Auth account via Cloud Function, deletes the Firestore document and subcollections, logs `admin_delete_user`, removes the row.
- **Alt:** Cancel → no deletion. Cloud Function failure → error shown, nothing partially deleted.

**Result:** Targeted user's data is created/updated/removed in Firebase Auth + Firestore as appropriate; all actions are logged with the admin as actor.

---

## UC17: Manage Admin Access — Grant, Edit, Revoke Permissions

**Actor:** Admin (`canManageAdmins`)

The 7 permission types: `canManageUsers`, `canManageContent`, `canViewLogs`, `canManageAdmins`, `canViewStats`, `canSendAnnouncements`, `canExportData`.

**17a. Grant Admin Access** — *Target must currently be a regular member*
- **Flow:** Admin confirms promotion intent → selects permissions from the 7 above in a modal → confirms → system sets `isAdmin=true` and saves `adminPermissions`, logs the action.
- **Alt:** Cancel at any step → no change. Confirming with zero permissions selected → system warns the new admin will have no access.

**17b. Edit Admin Permissions** — *Target is already an admin*
- **Flow:** Admin opens the permissions modal (pre-checked with current values), toggles checkboxes, saves → system updates `adminPermissions`, logs the action.
- **Alt:** Cancel → no changes saved.

**17c. Revoke Admin Access** — *Admin cannot revoke their own access*
- **Flow:** Admin clicks Revoke, confirms → system sets `isAdmin=false` and `adminPermissions={}`, logs the action.
- **Alt:** Cancel → no change. Target is the last remaining admin → system warns the platform would be left without one.

**Result:** Target's `isAdmin` flag and `adminPermissions` accurately reflect the granted/edited/revoked state; all changes are logged.

---

## UC18: View Activity Logs

**Actor:** Admin (`canViewLogs`)

- **Flow:** Admin opens Activity Logs → system shows the 200 most recent entries (event type, actor, timestamp, details), filterable by actor name or event type in real time.
- **Alt:** No logs → "No activity recorded yet." No filter matches → "No logs found." Older than 200 entries → not accessible in this view.
- **Result:** Read-only audit trail review.

---

## UC19: Moderate Content (Admin) — Manage Table, Pin/Unpin, Reports

**Actor:** Admin (`canManageContent`; UC19c has no specific permission listed)

**19a. Manage Community Content**
- **Flow:** Admin opens Manage Content → system lists all posts (author, truncated text, date, comment count) in a searchable table; admin expands a row to view comments inline and takes moderation action (delete post → **5d**, delete comment → **UC6**, pin → **19b**).
- **Alt:** No posts → "No posts found."

**19b. Pin/Unpin a Post**
- **Flow:** Admin clicks Pin → system sets `isPinned=true` and moves the post to the top of the feed.
- **Alt:** Already pinned → Unpin sets `isPinned=false`, post returns to chronological order.

**19c. View and Resolve Reports**
- **Flow:** Admin opens Reports → system lists all `reports` docs (reporter, reported content, reason, date, status) newest-first → admin reviews and clicks Resolve (policy violation, may also delete the content) or Dismiss (unfounded) → system updates `status`.
- **Alt:** No reports → "No reports at this time." Admin may delete content first (via **5d**/**UC6**) before resolving.

**Result:** Feed content, pin state, and report status all stay accurate and logged where applicable.

---

## UC20: Manage Slideshow (Admin)

**Actor:** Admin

- **Flow:** Admin opens Manage Slideshow → system loads the current banners from `siteSettings.slideshow` → admin adds an image (uploaded to Firebase Storage), captions it, and drags to reorder → system saves the updated array.
- **Alt:** Invalid/oversized file → error, not uploaded. Deleting an image removes it from Firestore and Storage. Removing all images hides the slideshow section on the dashboard.
- **Result:** Slideshow images/order/captions update live on the dashboard for all members.

---

## UC21: Export / Import Members (Excel)

**Actor:** Admin (`canExportData` / `canManageUsers`)

**21a. Export Members to Excel**
- **Flow:** Admin opens Export Members, checks which fields to include (name, email, phone, region, city, profession, etc.), clicks Export → system queries Firestore and downloads `Members_Export_[Date].xlsx` with one row per member.
- **Alt:** No fields selected → blocked with a prompt. Cancel → no file generated.

**21b. Import Members from Excel**
- **Flow:** Admin uploads a `.xlsx` file → system parses it row by row, validates required fields (name, email), format, and duplicates → creates a directory-only Firestore profile (no Auth account) for each valid, non-duplicate row → displays a summary ("X added, Y skipped, Z errors").
- **Alt:** Invalid file type → error. Missing required fields → row skipped as an error. Duplicate email → row skipped (not overwritten). Cancel → no records created.

**Result:** Export produces a read-only `.xlsx` snapshot; import creates new directory entries that require self-registration before they can log in.