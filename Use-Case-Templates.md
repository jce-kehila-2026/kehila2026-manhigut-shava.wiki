# Use Case Templates

## Use Case 1: Sign Up (Multi-Step Registration)

**Actor(s):** New user (unauthenticated)

**Description:** A new user registers by completing a four-step form collecting personal, professional, mutual help, and social information, then gains access to the platform.

**Preconditions**
- User does not already have an account
- User has access to a valid email address

**Basic Flow**
1. User navigates to the web application landing page
2. User clicks "Sign Up" or "Register"
3. System displays Step 1 (Personal Information): first name, last name, phone, email, birth date, region, religious identity, community ethnicity
4. User fills in Step 1 fields and clicks "Next"
5. System validates Step 1 and displays Step 2 (Education & Work): campus, degree information, employment sectors, current role, government/public roles
6. User fills in Step 2 fields and clicks "Next"
7. System validates Step 2 and displays Step 3 (Mutual Help): help areas (skills willing to share), mentoring role preference
8. User fills in Step 3 fields and clicks "Next"
9. System validates Step 3 and displays Step 4 (Social): LinkedIn, Instagram, Facebook, tagline, bio, agreement to terms
10. User completes Step 4 and clicks "Submit"
11. System validates all inputs (email uniqueness, required fields, format checks)
12. System creates the user account in Firebase Authentication
13. System stores all profile data in Firestore (users collection)
14. System redirects user to the email verification page
15. System sends a 6-digit OTP code to the user's email
16. System displays: "Welcome! Please verify your email to continue."

**Alternative Flows**
- **4a/6a/8a.** Required field is missing in any step:
  - System highlights the missing field in red
  - User must complete the missing field before advancing to the next step
- **11a.** Email already registered:
  - System displays error: "This email is already registered. Please log in or use a different email."
  - User is redirected to the login page or corrects the email
- **10a.** User has not agreed to terms:
  - System does not allow submission until the terms checkbox is checked
- **4a.** User clicks "Back" on any step:
  - System returns to the previous step with previously entered data preserved

**Postconditions**
- New user account created in Firebase Authentication
- Full profile document created in Firestore users collection with all submitted data
- User is directed to the email verification flow
- Profile is not searchable by other members until email is verified

---

## Use Case 2: Email/Password Login

**Actor(s):** Registered user (unauthenticated)

**Description:** A registered user logs in using their email address and password.

**Preconditions**
- User has a registered account
- User knows their email and password

**Basic Flow**
1. User navigates to the web application
2. System displays the login page with email and password fields
3. User enters their email address and password
4. User clicks "Log In"
5. System validates credentials against Firebase Authentication
6. System retrieves the user's profile from Firestore
7. System updates the user's lastSeen and isOnline status
8. System redirects user to the home dashboard

**Alternative Flows**
- **5a.** Invalid email or password:
  - System displays error: "Invalid email or password. Please try again."
  - User can re-enter credentials or click "Forgot Password"
- **5b.** Account not found:
  - System displays error: "No account found with this email."
  - User is prompted to sign up
- **5c.** Email not yet verified:
  - System notifies the user their email is not verified
  - System offers to resend the verification OTP

**Postconditions**
- User is authenticated and logged into the system
- User's isOnline status is set to true and lastSeen is updated
- User is on the home dashboard and can access all platform features

---

## Use Case 3: Google Sign-In

**Actor(s):** New or returning user with a Google account

**Description:** A user authenticates using their Google account via OAuth. If new to the platform, they are directed to complete their full profile.

**Preconditions**
- User has a valid Google account
- Browser allows pop-ups for Google OAuth

**Basic Flow**
1. User clicks "Sign in with Google" on the login/signup page
2. System opens the Google OAuth consent screen
3. User selects their Google account and grants permission
4. System receives authentication token from Google
5. System checks if a Firestore profile exists for this Google user
6. If returning user: system loads their profile and redirects to home dashboard
7. If new user: system creates a basic profile using Google account data (name, email, photo) and redirects user to the profile completion flow

**Alternative Flows**
- **3a.** User cancels Google OAuth:
  - System closes the pop-up and returns user to the login page
- **3b.** Google OAuth fails:
  - System displays error: "Google sign-in failed. Please try again or use email/password."
- **7a.** Email from Google is already registered with email/password:
  - System links the Google account to the existing account
  - System logs the user in and loads their existing profile

**Postconditions**
- User is authenticated and logged in
- If new user: basic profile created from Google data, user directed to complete profile
- If returning user: existing profile loaded, redirected to dashboard

---

## Use Case 4: Email Verification (OTP)

**Actor(s):** User who has just registered with email/password

**Description:** After email/password registration, the user verifies their email address by entering a 6-digit OTP code sent to their inbox.

**Preconditions**
- User has completed the registration form
- User has access to the email inbox used during registration

**Basic Flow**
1. System sends a 6-digit OTP code to the user's registered email
2. System displays the OTP verification page with a 6-digit input field
3. User opens their email and retrieves the OTP code
4. User enters the OTP code into the verification field
5. User clicks "Verify"
6. System validates the OTP against the stored code in Firestore (otps collection)
7. System marks the user's emailVerified flag as true
8. System deletes the used OTP from the otps collection
9. System redirects user to the home dashboard
10. System displays: "Your email has been verified! Welcome."

**Alternative Flows**
- **6a.** OTP code is incorrect:
  - System displays error: "Invalid code. Please check your email and try again."
  - User may re-enter the correct code
- **6b.** OTP code has expired:
  - System displays error: "This code has expired."
  - System offers "Resend Code" button
- **3a.** User did not receive the email:
  - User clicks "Resend Code"
  - System generates a new OTP and sends a new email
  - System displays: "A new code has been sent to your email."

**Postconditions**
- User's emailVerified status is set to true in Firestore
- User has full access to all platform features
- Used OTP is removed from the system

---

## Use Case 5: Password Reset

**Actor(s):** Registered user (unauthenticated) who forgot their password

**Description:** A user who has forgotten their password requests a password reset email and sets a new password.

**Preconditions**
- User has a registered email/password account
- User has access to their registered email inbox

**Basic Flow**
1. User clicks "Forgot Password" on the login page
2. System displays a form with an email input field
3. User enters their registered email address
4. User clicks "Send Reset Link"
5. System validates that the email exists in Firebase Authentication
6. System sends a password reset link via Firebase to the user's email
7. System displays: "Password reset email sent. Please check your inbox."
8. User opens their email and clicks the reset link
9. System displays a form for the user to enter a new password
10. User enters and confirms their new password
11. System updates the password in Firebase Authentication
12. System displays: "Password updated successfully. You can now log in."
13. User is redirected to the login page

**Alternative Flows**
- **5a.** Email not found in system:
  - System displays error: "No account found with this email address."
- **10a.** New password does not meet requirements:
  - System displays: "Password must be at least 8 characters."
  - User re-enters a valid password
- **8a.** Reset link has expired:
  - System displays: "This reset link has expired. Please request a new one."
  - User can restart from step 1

**Postconditions**
- User's password is updated in Firebase Authentication
- User can now log in with the new password
- Old password is no longer valid

---

## Use Case 6: Complete Profile After Google Sign-In

**Actor(s):** New user who just signed in via Google for the first time

**Description:** A user who authenticated with Google for the first time completes their detailed platform profile by filling in the same multi-step form used during email registration.

**Preconditions**
- User has successfully authenticated via Google OAuth
- No full Firestore profile exists for this user yet (only basic Google data: name, email, photo)

**Basic Flow**
1. System detects missing profile data after Google login
2. System redirects user to the profile completion form
3. System pre-fills the user's name and email from their Google account data
4. User completes the same four steps as Use Case 1 (filling personal, professional, mutual help, and social fields)
5. User submits the completed profile
6. System saves all profile data to Firestore users collection
7. System redirects user to the home dashboard

**Alternative Flows**
- **4a.** User skips optional fields:
  - System saves profile with partial data; completion percentage is calculated and shown as a nudge on the dashboard
- **5a.** Validation error on a required field:
  - System highlights the field and prevents submission until corrected

**Postconditions**
- Full profile document exists in Firestore for this user
- User's profile is visible in the member directory and searchable by other members
- Profile completion percentage is calculated and tracked

---

## Use Case 7: View Home Dashboard

**Actor(s):** Authenticated graduate

**Description:** A logged-in graduate views their personalized home dashboard showing a snapshot of platform activity, quick navigation, pending help requests, suggested members, and personal status indicators.

**Preconditions**
- Graduate is logged in to the system

**Basic Flow**
1. Graduate logs in or navigates to Home
2. System retrieves the user's profile data and relevant platform activity from Firestore
3. System displays the home dashboard containing:
   - Quick-access navigation circles (Community, Messages, Search, Profile)
   - Profile completion progress bar (if profile is incomplete)
   - Up to 3 pending help requests received (desktop) or 2 (mobile)
   - Up to 4 suggested members to connect with, ordered by recent activity
   - Slideshow banner with community announcements
   - Birthday banner (if today is the user's birthday)
   - Birthday coming-soon indicator (if birthday is within 7 days)
4. System displays a tutorial popup on first visit in this browser
5. System displays a welcome overlay on first login of the session

**Alternative Flows**
- **3a.** No pending help requests:
  - The help requests section displays: "No pending help requests."
- **3b.** Profile is 100% complete:
  - Profile completion nudge is not shown
- **3c.** No slideshow images configured:
  - Slideshow section is hidden
- **5a.** Returning visit in the same session:
  - Welcome overlay is not shown again

**Postconditions**
- Graduate has a snapshot of their activity and platform notifications
- Graduate can navigate to any main section from the dashboard

---

## Use Case 8: View and Manage Notifications

**Actor(s):** Authenticated graduate

**Description:** A logged-in graduate views real-time notifications about platform events (messages, help requests, post likes, comments, birthday wishes) and can mark them read or clear them all.

**Preconditions**
- Graduate is logged in to the system
- At least one notification exists for this user in Firestore

**Basic Flow**
1. System displays a bell icon in the navigation bar with an unread count badge
2. Graduate clicks the bell icon
3. System opens a notifications dropdown panel
4. System retrieves the graduate's 50 most recent notifications from Firestore, ordered newest first
5. System displays each notification with: event type, sender name/avatar, and timestamp
6. Graduate clicks a specific notification
7. System navigates graduate to the relevant content (the message, post, or profile)
8. System marks the clicked notification as read (read = true)

**Alternative Flows**
- **4a.** No notifications exist:
  - Panel displays: "You have no notifications."
- Graduate clicks "Mark All Read":
  - System sets read = true on all unread notifications
  - Unread badge counter resets to zero
- Graduate clicks "Clear All":
  - System deletes all notification documents for this user
  - Panel becomes empty

**Postconditions**
- Viewed/clicked notifications are marked as read
- Unread badge count reflects remaining unread notifications
- Graduate has been navigated to the relevant content if a notification was clicked

---

## Use Case 9: Create a Post

**Actor(s):** Authenticated graduate

**Description:** A graduate writes and publishes a new post to the community feed, optionally attaching an image.

**Preconditions**
- Graduate is logged in to the system

**Basic Flow**
1. Graduate navigates to the Community section
2. System displays the community feed with a post creation box at the top
3. Graduate clicks the post creation area and types their message
4. Graduate optionally clicks the image attachment icon and selects an image file
5. System uploads the image to Firebase Storage and shows a preview
6. Graduate clicks "Post"
7. System validates the post (not empty, within size limits)
8. System saves the post to Firestore posts collection with: authorId, text, mediaUrls, createdAt, likesCount=0, commentCount=0, repostCount=0
9. System logs the action in activityLogs (type: "post")
10. System displays the new post at the top of the community feed

**Alternative Flows**
- **7a.** Post text is empty and no image attached:
  - System prevents submission and highlights the text field
- **7b.** Image file is too large:
  - System displays error: "Image file too large. Please choose a smaller image."
- Graduate clicks cancel before posting:
  - System discards the draft and closes the post creation area

**Postconditions**
- New post is saved in Firestore and visible to all community members
- Action is recorded in the activity log
- Post has initial likesCount=0, commentCount=0, repostCount=0

---

## Use Case 10: View Community Feed

**Actor(s):** Authenticated graduate

**Description:** A graduate scrolls through the community feed to read posts from all members, with pinned posts displayed first.

**Preconditions**
- Graduate is logged in to the system
- Posts exist in the Firestore posts collection

**Basic Flow**
1. Graduate navigates to the Community section
2. System retrieves posts from Firestore ordered by newest first
3. System places pinned posts (isPinned = true) at the top of the feed
4. System displays each post card showing: author avatar and name, timestamp, post text, media (if any), like count, comment count, repost count, and action buttons (like, comment, repost, translate)
5. Graduate scrolls down and the system loads more posts (infinite scroll)
6. Graduate can expand a post to view all comments inline

**Alternative Flows**
- **2a.** No posts exist yet:
  - System displays: "Be the first to post in the community!"
- **5a.** No more posts to load:
  - System displays: "You've reached the end of the feed." and stops loading

**Postconditions**
- Graduate has viewed current community content
- Feed reflects real-time content as new posts are created by other members

---

## Use Case 11: Like a Post

**Actor(s):** Authenticated graduate

**Description:** A graduate likes or unlikes a community post. The post author receives a notification when their post is liked.

**Preconditions**
- Graduate is logged in
- The post exists in the community feed

**Basic Flow**
1. Graduate views a post in the community feed
2. Graduate clicks the heart/like icon on the post
3. System adds the graduate's user ID to the post's likedBy array
4. System increments the post's likesCount by 1
5. System sends a notification to the post author: "[Name] liked your post"
6. System updates the like icon to show the active/liked state

**Alternative Flows**
- **2a.** Graduate has already liked the post (unlike):
  - System removes the graduate's user ID from the likedBy array
  - System decrements likesCount by 1
  - System updates the icon to show the unliked state
  - No additional notification is sent

**Postconditions**
- Post's like count is updated in Firestore
- If liked (not unliked), the post author has received a notification
- Graduate's like state is visually reflected on the post

---

## Use Case 12: Comment on a Post

**Actor(s):** Authenticated graduate

**Description:** A graduate adds a comment to a community post. The post author receives a notification.

**Preconditions**
- Graduate is logged in
- The post exists and is visible in the feed

**Basic Flow**
1. Graduate clicks "Comment" on a post or expands the post to see the comment section
2. System displays existing comments and a text input field
3. Graduate types their comment text
4. Graduate clicks "Post Comment" or presses Enter
5. System validates the comment (not empty)
6. System saves the comment to the post's comments subcollection: authorId, text, authorAvatar, createdAt
7. System increments the post's commentCount by 1
8. System sends a notification to the post author: "[Name] commented on your post"
9. System displays the new comment in the comment list

**Alternative Flows**
- **5a.** Comment is empty:
  - System prevents submission and shows: "Comment cannot be empty."

**Postconditions**
- Comment is saved in Firestore under the post's comments subcollection
- Post's commentCount is incremented
- Post author has received a notification

---

## Use Case 13: Edit a Comment

**Actor(s):** Comment author

**Description:** A graduate who wrote a comment edits its text after posting.

**Preconditions**
- Graduate is logged in
- Graduate is the author of the comment

**Basic Flow**
1. Graduate locates their comment on a post
2. Graduate clicks the edit icon (pencil) on their comment
3. System replaces the displayed text with an editable input field pre-filled with the current text
4. Graduate modifies the text
5. Graduate clicks "Save"
6. System validates the edited text (not empty)
7. System updates the comment's text and sets an edited flag to true in Firestore
8. System displays the updated comment marked as "(edited)"

**Alternative Flows**
- **6a.** Edited text is empty:
  - System displays error: "Comment cannot be empty."
  - Graduate must enter text or cancel
- Graduate clicks "Cancel":
  - System discards the changes and restores the original text

**Postconditions**
- Comment text is updated in Firestore
- Comment is visually marked as edited for all viewers

---

## Use Case 14: Delete a Comment

**Actor(s):** Comment author OR Admin (with canManageContent permission)

**Description:** A graduate deletes their own comment, or an admin removes any comment from a post.

**Preconditions**
- User is logged in
- User is the comment author OR has canManageContent admin permission

**Basic Flow**
1. User locates the comment on a post
2. User clicks the delete icon (trash) on the comment
3. System displays a confirmation dialog: "Are you sure you want to delete this comment?"
4. User confirms deletion
5. System deletes the comment document from Firestore
6. System decrements the post's commentCount by 1
7. If deleted by admin: system logs the action in activityLogs (type: "admin_delete_comment")
8. System removes the comment from the UI

**Alternative Flows**
- **4a.** User clicks "Cancel" in the confirmation dialog:
  - System dismisses the dialog; comment is not deleted

**Postconditions**
- Comment is permanently removed from Firestore
- Post's commentCount is decremented
- If an admin action, an activity log entry is created

---

## Use Case 15: Edit a Post

**Actor(s):** Post author

**Description:** A graduate edits the text or media of their own community post.

**Preconditions**
- Graduate is logged in
- Graduate is the author of the post

**Basic Flow**
1. Graduate locates their post in the community feed
2. Graduate clicks the edit option on the post (pencil icon or menu)
3. System displays the post in editable mode with the current text and media
4. Graduate modifies the text and/or updates the attached media
5. Graduate clicks "Save"
6. System validates the updated content (not empty)
7. System updates the post document in Firestore
8. System logs the action in activityLogs (type: "post_edit")
9. System displays the updated post in the feed

**Alternative Flows**
- **6a.** Post text is empty and no media attached:
  - System prevents saving and shows an error
- Graduate clicks "Cancel":
  - System discards changes and returns to the original post view

**Postconditions**
- Post content is updated in Firestore and reflected immediately in the feed
- Action is logged in activityLogs

---

## Use Case 16: Delete a Post

**Actor(s):** Post author OR Admin (with canManageContent permission)

**Description:** A graduate deletes their own post and all its comments. An admin can delete any post from the platform.

**Preconditions**
- User is logged in
- User is the post author OR has canManageContent admin permission

**Basic Flow**
1. User locates the post in the community feed or admin content table
2. User clicks the delete option on the post
3. System displays a confirmation dialog: "Are you sure you want to delete this post? All comments will also be deleted."
4. User confirms deletion
5. System deletes all comment documents in the post's comments subcollection
6. System deletes the post document from Firestore
7. System logs the action in activityLogs (type: "post_delete" or "admin_delete_post")
8. System removes the post from the UI

**Alternative Flows**
- **4a.** User clicks "Cancel" in the confirmation dialog:
  - System dismisses the dialog; post is not deleted

**Postconditions**
- Post and all its comments are permanently removed from Firestore
- Feed no longer shows the deleted post
- Action is recorded in activityLogs

---

## Use Case 17: Translate a Post

**Actor(s):** Authenticated graduate

**Description:** A graduate translates a post's text to their device language using Google Translate, and can revert to the original.

**Preconditions**
- Graduate is logged in
- Post contains text content

**Basic Flow**
1. Graduate views a post written in a language they don't understand
2. Graduate clicks the "Translate" button on the post
3. System sends the post text to the Google Translate API
4. System receives the translated text
5. System replaces the post's displayed text with the translated version
6. System shows a "Show original" link next to the translated post

**Alternative Flows**
- **3a.** Translation API fails or is unavailable:
  - System displays error: "Translation unavailable. Please try again."
- Graduate clicks "Show original":
  - System replaces translated text with the original post content
  - "Translate" button is restored to its original state

**Postconditions**
- Post text is displayed in the graduate's device language
- Graduate can revert to the original text at any time
- No changes are made to the post's stored content in Firestore

---

## Use Case 18: Repost/Share a Post

**Actor(s):** Authenticated graduate

**Description:** A graduate reshares another member's post to the community feed, optionally adding personal commentary alongside it.

**Preconditions**
- Graduate is logged in
- The original post exists in the community feed

**Basic Flow**
1. Graduate clicks the "Repost" icon on a post
2. System displays a modal showing a preview of the original post and a text field for personal commentary
3. Graduate optionally types their commentary
4. Graduate clicks "Repost"
5. System creates a new post document in Firestore with: authorId (reposting graduate), text (commentary), repostOf (reference to original post)
6. System increments the original post's repostCount by 1
7. System displays the repost in the feed showing both the commentary and the embedded original post

**Alternative Flows**
- Graduate clicks "Cancel":
  - System dismisses the modal without creating a repost

**Postconditions**
- New repost document created in Firestore
- Original post's repostCount incremented
- Repost appears in the community feed

---

## Use Case 19: Report a Post or Comment

**Actor(s):** Authenticated graduate

**Description:** A graduate flags a post or comment as inappropriate and submits a report for admin review.

**Preconditions**
- Graduate is logged in
- The reported post or comment exists in the feed

**Basic Flow**
1. Graduate sees a post or comment they consider inappropriate
2. Graduate clicks the report icon/option on the post or comment
3. System displays a report modal with reason options (e.g., spam, harassment, inappropriate content, misinformation)
4. Graduate selects a reason
5. Graduate clicks "Submit Report"
6. System saves a report document in Firestore reports collection: reporterId, targetId, targetType ("post" or "comment"), reason, status="pending", createdAt
7. System closes the modal and displays: "Report submitted. Thank you for helping keep the community safe."

**Alternative Flows**
- Graduate clicks "Cancel":
  - System closes the modal without saving a report
- Graduate has already reported this content:
  - System displays: "You have already reported this content."

**Postconditions**
- Report is saved in Firestore with status "pending" for admin review
- Graduate receives on-screen confirmation that the report was submitted

---

## Use Case 20: Send a Birthday Greeting

**Actor(s):** Authenticated graduate

**Description:** A graduate sends a birthday greeting to a community member whose birthday falls on today's date, via a one-click wish interaction visible on the dashboard or their profile.

**Preconditions**
- Graduate is logged in
- Another member's birthDate field matches today's date

**Basic Flow**
1. System detects it is another member's birthday
2. System displays a birthday indicator (balloon icon or banner) next to that member on the dashboard or their profile page
3. Graduate clicks the balloon/birthday wish icon
4. System records the wish in the member's birthdayWishes subcollection: wisherId, wisherName, timestamp
5. System sends a notification to the birthday member: "[Name] sent you a birthday greeting!"
6. System updates the wish count badge on the birthday indicator
7. System displays confirmation to the wishing graduate: "Birthday wish sent!"

**Alternative Flows**
- Graduate has already sent a wish to this person today:
  - Wish icon is shown in an active/sent state
  - Clicking again has no effect (no duplicate wish is recorded)

**Postconditions**
- Birthday wish recorded in the member's birthdayWishes subcollection
- Birthday member receives a notification
- Wish count badge is incremented on the birthday indicator

---

## Use Case 21: Start a Direct Message Conversation

**Actor(s):** Authenticated graduate

**Description:** A graduate initiates a one-on-one private conversation with another member by clicking a message button on their profile or search result card.

**Preconditions**
- Graduate is logged in
- The recipient is a registered member of the platform

**Basic Flow**
1. Graduate views another member's profile or their card in search results
2. Graduate clicks the "Message" button
3. System checks whether a direct conversation already exists between these two users
4. If no existing conversation: system creates a new conversation document in Firestore (type: "direct", participants array, participantNames, participantAvatars)
5. If conversation already exists: system retrieves the existing conversation document
6. System navigates the graduate to the Messages section with the conversation open

**Alternative Flows**
- Graduate attempts to message themselves:
  - System prevents this action

**Postconditions**
- A direct message conversation exists between the two users in Firestore
- Graduate is in the Messages section with the conversation open and ready to type

---

## Use Case 22: Send a Text Message

**Actor(s):** Conversation participant (authenticated graduate)

**Description:** A graduate sends a text message within an open direct message conversation.

**Preconditions**
- Graduate is logged in
- A direct message conversation is open

**Basic Flow**
1. Graduate types their message in the chat input field
2. System shows a real-time typing indicator to the other participant
3. Graduate presses Enter or clicks the send button
4. System validates the message (not empty)
5. System saves the message to the conversation's messages subcollection: senderId, text, createdAt, readBy=[], reactions={}
6. System updates the conversation's lastMessage field with the new message preview and timestamp
7. System increments the recipient's unreadCounts in the conversation document
8. System sends a notification to the recipient: "[Name] sent you a message"
9. System logs the action in activityLogs (type: "message")
10. System displays the sent message in the chat UI aligned to the right

**Alternative Flows**
- **4a.** Message is empty:
  - System does not send; send button remains inactive
- Recipient is currently viewing the same conversation:
  - System marks the message as read automatically
  - No notification is sent to the recipient

**Postconditions**
- Message is stored in Firestore under the conversation's messages subcollection
- Conversation's lastMessage and timestamp are updated
- Recipient has an unread notification if they were not viewing the conversation

---

## Use Case 23: Send an Image Message

**Actor(s):** Conversation participant (authenticated graduate)

**Description:** A graduate sends an image file within a direct message conversation.

**Preconditions**
- Graduate is logged in
- A direct message conversation is open

**Basic Flow**
1. Graduate clicks the image/attachment icon in the chat input area
2. System opens a file picker dialog
3. Graduate selects an image file from their device
4. System validates the file (image format, size limit)
5. System uploads the image to Firebase Storage
6. System creates a message document in Firestore: senderId, type="image", imageUrl (Storage download URL), createdAt
7. System updates the conversation's lastMessage field
8. System increments the recipient's unreadCounts
9. System displays the image thumbnail in the chat UI

**Alternative Flows**
- **4a.** File is not a valid image format:
  - System displays error: "Please select a valid image file."
- **4b.** File exceeds the size limit:
  - System displays error: "Image is too large. Please choose a smaller file."
- Graduate closes the file picker without selecting a file:
  - No action is taken

**Postconditions**
- Image is stored in Firebase Storage
- Image message document is saved in Firestore
- Recipient can view the image in the conversation

---

## Use Case 24: Edit a Message

**Actor(s):** Message sender

**Description:** A graduate edits the text of a message they sent within the allowed time window (5 minutes).

**Preconditions**
- Graduate is logged in and is the sender of the message
- Message was sent within the last 5 minutes

**Basic Flow**
1. Graduate hovers over or right-clicks their sent message
2. System displays message options including "Edit"
3. Graduate clicks "Edit"
4. System replaces the message with an editable input field pre-filled with the current text
5. Graduate modifies the text
6. Graduate clicks "Save"
7. System updates the message's text field and sets edited=true in Firestore
8. System displays the message marked as "(edited)"

**Alternative Flows**
- Message is older than 5 minutes:
  - System does not display the "Edit" option for that message
- Graduate clicks "Cancel":
  - System discards the change and restores the original text

**Postconditions**
- Message text is updated in Firestore
- Message is visually marked as "(edited)" in the conversation for both participants

---

## Use Case 25: Delete a Message

**Actor(s):** Message sender

**Description:** A graduate soft-deletes a message they sent, hiding its content and replacing it with a placeholder for both conversation participants.

**Preconditions**
- Graduate is logged in and is the sender of the message

**Basic Flow**
1. Graduate hovers over or right-clicks their sent message
2. System displays message options including "Delete"
3. Graduate clicks "Delete"
4. System displays confirmation: "Are you sure you want to delete this message?"
5. Graduate confirms
6. System sets the message's deleted flag to true in Firestore
7. System replaces the message content in the UI with "[Message deleted]" for both participants

**Alternative Flows**
- Graduate clicks "Cancel":
  - System dismisses the dialog; message is not deleted

**Postconditions**
- Message is soft-deleted (deleted flag = true in Firestore)
- Message content is hidden from both participants and replaced with the placeholder text

---

## Use Case 26: React to a Message

**Actor(s):** Conversation participant (authenticated graduate)

**Description:** A graduate adds an emoji reaction to a message in a direct conversation. They can also remove their reaction.

**Preconditions**
- Graduate is logged in
- A direct message conversation is open

**Basic Flow**
1. Graduate long-presses (mobile) or hovers (desktop) on a message
2. System displays an emoji picker with reaction options
3. Graduate taps or clicks an emoji
4. System adds the graduate's user ID to the message's reactions object under the selected emoji key in Firestore
5. System displays the emoji reaction count inline beneath the message

**Alternative Flows**
- Graduate selects an emoji they already reacted with (toggle off):
  - System removes their user ID from that emoji's reactors array
  - Reaction count decrements; if no reactors remain, the emoji is removed from display

**Postconditions**
- Message's reactions object is updated in Firestore
- Reaction emoji(s) are displayed below the message with accurate counts

---

## Use Case 27: Reply to a Message

**Actor(s):** Conversation participant (authenticated graduate)

**Description:** A graduate sends a reply that is contextually linked to a specific earlier message in the conversation.

**Preconditions**
- Graduate is logged in
- A direct message conversation is open

**Basic Flow**
1. Graduate swipes right (mobile) or clicks the reply icon (desktop) on a message
2. System displays a reply preview bar above the input showing the original message
3. Graduate types their reply
4. Graduate clicks "Send"
5. System saves the reply as a new message document with a replyTo field referencing the original message ID
6. System displays the reply in the chat with the original message quoted above it

**Alternative Flows**
- Graduate clicks the X to cancel the reply:
  - System dismisses the reply preview bar
  - Graduate can now type a regular message without a reply reference

**Postconditions**
- Reply message is saved in Firestore with a replyTo reference to the original message
- Reply is displayed with the quoted original message context visible in the conversation

---

## Use Case 28: Search for Members

**Actor(s):** Authenticated graduate

**Description:** A graduate searches the member directory to find other community members by name, profession/help area, or region.

**Preconditions**
- Graduate is logged in
- There are registered members in the Firestore users collection

**Basic Flow**
1. Graduate navigates to the "Support" or "Members" section
2. System displays the member search interface with: keyword input field, filter dropdowns (profession/help area, region), and a card/table view toggle
3. Graduate enters a keyword (e.g., name, profession, skill) and/or selects filters
4. System queries Firestore for matching user documents
5. System displays matching members as cards or table rows showing: name, avatar, profession, region, and online status indicator
6. Graduate clicks on a member card or row to view their full profile

**Alternative Flows**
- **4a.** No members match the search:
  - System displays: "No members found matching your search. Try different keywords."
- **3a.** Graduate enters no search term:
  - System displays all members (unfiltered), sorted by recent activity
- Graduate toggles between card and table view:
  - System re-renders current results in the selected layout

**Postconditions**
- Graduate sees a list of members matching their criteria
- Graduate can navigate to any member's profile to message them, send a help request, or connect

---

## Use Case 29: Send a Help Request

**Actor(s):** Graduate seeking assistance

**Description:** A graduate sends a help request to another community member, describing what help they need. The recipient is notified and receives an interactive in-chat prompt to accept or decline.

**Preconditions**
- Graduate is logged in
- The target member exists in the system
- Graduate has not already sent a pending request to this same person

**Basic Flow**
1. Graduate views a member's profile or card in the Members section
2. Graduate clicks "Send Help Request"
3. System displays a modal asking for help request details (optional message describing the need)
4. Graduate fills in the message and clicks "Send"
5. System creates a helpRequest document in Firestore: fromUserId, toId, fromUserName, toUserName, fromUserProfession, status="pending", createdAt, requestMessage
6. System sends a notification to the recipient: "[Name] sent you a help request"
7. System creates or opens the direct message conversation between the two users
8. System inserts a special interactive message (type: "helpRequestPrompt") in the conversation for the recipient to accept or decline
9. System displays confirmation to the requesting graduate: "Help request sent!"

**Alternative Flows**
- Graduate clicks "Cancel" in the modal:
  - System dismisses the modal; no request is created
- **5a.** No conversation yet exists between the two users:
  - System auto-creates the DM conversation before inserting the prompt message

**Postconditions**
- HelpRequest document created in Firestore with status="pending"
- Recipient receives a notification and an interactive in-chat prompt
- Requesting graduate is aware the request has been sent

---

## Use Case 30: Respond to a Help Request (Accept/Decline)

**Actor(s):** Help request recipient (authenticated graduate)

**Description:** A graduate who received a help request views an interactive prompt in their DM conversation and chooses to accept or decline.

**Preconditions**
- Graduate is logged in
- A pending help request exists for this graduate (toId == current user)

**Basic Flow**
1. Graduate receives a notification about a new help request
2. Graduate navigates to Messages and opens the conversation with the requester
3. System displays the help request prompt message with "Accept" and "Decline" buttons and the request details
4. Graduate reads the request
5. Graduate clicks "Accept"
6. System updates the helpRequest document status to "accepted" in Firestore
7. System sets the prompt message's responded=true and response="accepted"
8. System logs the action in activityLogs (type: "request_accepted")
9. System automatically sends a reply in the chat: "Hi, how can I help you?"
10. System sends a notification to the requester: "[Name] accepted your help request"
11. System shows confirmation: "Request accepted."

**Alternative Flows**
- **5a.** Graduate clicks "Decline":
  - System updates helpRequest status to "declined"
  - System sets the prompt message's response="declined"
  - System logs action in activityLogs (type: "request_declined")
  - System sends notification to requester: "[Name] is unable to help at this time."
  - No automatic chat message is sent
- **3a.** Graduate views the prompt but does not respond yet:
  - Prompt message remains with both buttons active; graduate can respond at any time

**Postconditions (Accept)**
- HelpRequest status is "accepted" in Firestore
- An active DM conversation is underway between both parties
- Requester is notified of the acceptance

**Postconditions (Decline)**
- HelpRequest status is "declined" in Firestore
- Requester is notified of the decline
- No automatic messages are exchanged unless one party initiates

---

## Use Case 31: View My Help Requests

**Actor(s):** Authenticated graduate

**Description:** A graduate reviews the full history of help requests they have sent and help requests they have received, along with the status of each.

**Preconditions**
- Graduate is logged in

**Basic Flow**
1. Graduate navigates to the Support/Members section and selects the Help Requests tab
2. System retrieves all help requests from Firestore where fromUserId == current user (sent) and toId == current user (received)
3. System displays two tabs: "My Requests" and "Received Requests"
4. My Requests tab: shows each sent request with recipient name, request date, and status (pending/accepted/declined)
5. Received Requests tab: shows each received request with sender name, request date, and status

**Alternative Flows**
- No requests of either type exist:
  - The respective tab displays: "No requests found."

**Postconditions**
- Graduate can see the complete history and current status of all help requests in both directions

---

## Use Case 32: View Own Profile

**Actor(s):** Authenticated graduate

**Description:** A graduate views their own complete profile including all personal, professional, social, and help area information, and can access profile editing from the same page.

**Preconditions**
- Graduate is logged in

**Basic Flow**
1. Graduate clicks "Profile" in the navigation bar or sidebar
2. System retrieves the graduate's complete profile from Firestore users collection
3. System displays the full profile: avatar, name, tagline, bio, email, phone, region, city, birth date, profession, employment sectors, campus, degree, social links (LinkedIn, Instagram, Facebook), help areas, mentoring preference, religious identity, community ethnicity
4. System displays a profile completion percentage progress bar
5. System shows a "Birthday Wishes" tab with all wishes received on past birthdays
6. Graduate can click "Edit Profile" to modify any section

**Alternative Flows**
- Profile fields are incomplete:
  - Missing fields show placeholder text (e.g., "—" or "Not provided")
  - Completion percentage nudge is highlighted to encourage filling missing data

**Postconditions**
- Graduate has a full view of their profile as stored in Firestore
- Graduate can navigate to edit any section of the profile

---

## Use Case 33: View Another Member's Profile

**Actor(s):** Authenticated graduate

**Description:** A graduate views the public profile of another community member by clicking their name or avatar from anywhere in the platform (feed, search, chat, notifications).

**Preconditions**
- Graduate is logged in
- The member's profile document exists in Firestore

**Basic Flow**
1. Graduate clicks on a member's name or avatar
2. System retrieves the member's public profile data from Firestore
3. System displays the member's profile: avatar, name, tagline, bio, profession, region, help areas, social links (LinkedIn, Instagram, Facebook), online status indicator
4. System shows action buttons: "Message", "Send Help Request", "Connect"
5. Graduate can navigate to the "Birthday Wishes" tab to view greetings received by this member
6. Graduate clicks "Message" → directed to Use Case 21 (Start DM Conversation)
7. Graduate clicks "Send Help Request" → directed to Use Case 29
8. Graduate clicks "Connect" → directed to Use Case 37

**Alternative Flows**
- **3a.** Member has a partially complete profile:
  - System shows only the fields that have been filled in

**Postconditions**
- Graduate has viewed the member's public profile
- Graduate can initiate contact, send a help request, or connect directly from the profile page

---

## Use Case 34: Edit Own Profile

**Actor(s):** Authenticated graduate

**Description:** A graduate updates their profile information including personal details, professional information, social media links, bio, and help areas.

**Preconditions**
- Graduate is logged in

**Basic Flow**
1. Graduate navigates to their Profile page
2. Graduate clicks "Edit Profile" or the edit icon on a specific field section
3. System displays profile fields in editable form
4. Graduate updates any desired fields (name, phone, city, profession, bio, help areas, social links, etc.)
5. Graduate clicks "Save Changes"
6. System validates the inputs (required fields not empty, correct email format)
7. System updates the user document in Firestore with the new data
8. System logs the action in activityLogs (type: "profile_update")
9. System displays: "Profile updated successfully."

**Alternative Flows**
- **6a.** Required field is cleared:
  - System displays error: "This field is required." and prevents saving
- **6b.** Email changed to one already in use by another member:
  - System displays error: "This email is already in use."
- Graduate clicks "Cancel":
  - System discards all changes and reverts to the last saved profile data

**Postconditions**
- Profile is updated in Firestore
- Updated data is immediately reflected in the feed, search results, and members directory
- Action is recorded in the activity log

---

## Use Case 35: Upload or Change Profile Avatar

**Actor(s):** Authenticated graduate

**Description:** A graduate uploads a new profile photo or replaces their current one, using an in-app crop and rotate tool before saving.

**Preconditions**
- Graduate is logged in and is on their Profile page

**Basic Flow**
1. Graduate clicks on their current avatar (or the placeholder if none is set)
2. System opens a file picker dialog
3. Graduate selects an image file from their device
4. System displays a crop/rotate modal showing the selected image
5. Graduate adjusts the crop area and rotation to their preference
6. Graduate clicks "Save" or "Apply"
7. System uploads the cropped image to Firebase Storage
8. System retrieves the download URL from Storage
9. System updates the user's photoURL/avatarUrl field in Firestore
10. System displays the new avatar on the profile page

**Alternative Flows**
- **3a.** Selected file is not a valid image format:
  - System displays error: "Please select a valid image file."
- **3b.** File exceeds the size limit:
  - System displays error: "Image is too large. Please choose a smaller file."
- Graduate clicks "Cancel" in the crop modal:
  - System discards the selection and keeps the current avatar unchanged

**Postconditions**
- New avatar image is stored in Firebase Storage
- User's photoURL/avatarUrl in Firestore is updated to the new image URL
- New avatar is displayed everywhere the graduate appears across the platform

---

## Use Case 36: View Birthday Wishes on a Profile

**Actor(s):** Authenticated graduate

**Description:** A graduate views the birthday wishes received by themselves or another member, displayed as a dedicated tab on the profile page.

**Preconditions**
- Graduate is logged in
- The profile page is open (own or another member's)

**Basic Flow**
1. Graduate navigates to a profile (their own or another member's)
2. Graduate clicks the "Birthday Wishes" tab
3. System retrieves all birthday wish documents from the birthdayWishes subcollection under the user's Firestore document
4. System displays each wish showing: wisher's name, wish message (if any), and date sent
5. Graduate scrolls through the list of wishes

**Alternative Flows**
- **3a.** No birthday wishes have been sent to this member yet:
  - System displays: "No birthday wishes yet."

**Postconditions**
- Graduate has viewed the birthday wishes list for the profile
- No data is modified

---

## Use Case 37: Connect with a Member

**Actor(s):** Authenticated graduate

**Description:** A graduate connects with another community member to build their professional network within the platform. The connection can also be removed.

**Preconditions**
- Graduate is logged in
- Graduate is viewing another member's profile or card

**Basic Flow**
1. Graduate clicks the "Connect" button on a member's profile or card
2. System creates a connection document in the Firestore networks collection: fromUserId, toUserId
3. System increments the networksCount on both users' documents
4. System updates the "Connect" button to show a connected/active state on the profile

**Alternative Flows**
- Graduate is already connected with this member (disconnect):
  - "Connect" button appears as "Connected"
  - Graduate clicks to disconnect
  - System removes the network document and decrements both users' networksCount
  - Button returns to the unconnected state

**Postconditions**
- Connection document created in Firestore networks collection
- Both users' networksCount is incremented
- Connection status is reflected on both profiles

---

## Use Case 38: View Admin Dashboard Statistics

**Actor(s):** Admin (with canViewStats permission)

**Description:** An admin views a real-time analytics dashboard showing platform-wide statistics about members, content, activity, and demographic distributions.

**Preconditions**
- Admin is logged in with canViewStats permission
- The system has operational data (members, posts, conversations)

**Basic Flow**
1. Admin navigates to the Admin section and selects the Dashboard tab
2. System retrieves aggregated data from Firestore collections
3. System displays the statistics dashboard with:
   - Total Members: Count of all registered users
   - Online Now: Count of users where isOnline = true
   - Verified Members: Count of users where emailVerified = true
   - New This Week: Registrations in the last 7 days
   - Total Posts: Count of the posts collection
   - Total Conversations: Count of the conversations collection
   - Total Admins: Count of users where isAdmin = true
   - Top Professions: Bar chart/list of most common member professions
   - Top Cities: Distribution of members by city
   - Top Regions: Distribution of members by region
   - Top Ethnicities / Top Religions: Admin-only demographic distributions
   - Recent Members: List of the most recently registered members

**Alternative Flows**
- **3a.** No data available for a specific metric:
  - System displays "0" or "N/A" for that metric
- Admin clicks on a specific metric card:
  - System may show a drill-down view with additional detail

**Postconditions**
- Admin has reviewed current platform statistics
- No data is modified
- Statistics remain on screen for continuous monitoring

---

## Use Case 39: Search and View Users (Admin)

**Actor(s):** Admin (with canManageUsers permission)

**Description:** An admin searches the full user directory to locate specific members for management actions such as edit, delete, or promotion.

**Preconditions**
- Admin is logged in with canManageUsers permission

**Basic Flow**
1. Admin navigates to the Admin section and selects "Manage Users"
2. System retrieves and displays all users in a searchable table
3. Each row shows: name, email, profession, city, admin badge (if applicable), and verification status
4. Admin types in the search bar to filter by name, email, profession, or city
5. System dynamically filters the table in real time
6. Admin clicks on a user row to access management actions (edit, delete, promote)

**Alternative Flows**
- **4a.** Search yields no results:
  - System displays: "No users found matching your search."
- Admin clears the search field:
  - System returns to displaying all users in the table

**Postconditions**
- Admin has identified the target user
- No data is modified in this use case; management actions are separate

---

## Use Case 40: Edit a User Profile (Admin)

**Actor(s):** Admin (with canManageUsers permission)

**Description:** An admin edits the profile fields of any registered user, including name, contact details, professional information, and admin status.

**Preconditions**
- Admin is logged in with canManageUsers permission
- The target user exists in the system

**Basic Flow**
1. Admin locates the target user in the Manage Users table (see Use Case 39)
2. Admin clicks "Edit" on the user row
3. System displays an edit modal pre-filled with the user's current data
4. Admin modifies desired fields (first name, last name, phone, city, profession, bio, isAdmin)
5. Admin clicks "Save"
6. System validates the inputs
7. System updates the user's document in Firestore
8. System logs the action in activityLogs (type: "admin_edit_profile", actorId: admin's user ID)
9. System closes the modal and reflects changes in the users table

**Alternative Flows**
- **6a.** Required field is cleared:
  - System displays an error and prevents saving
- Admin clicks "Cancel":
  - System closes the modal without saving any changes

**Postconditions**
- User's profile is updated in Firestore
- Action is recorded in the activity log with the admin's ID as the actor

---

## Use Case 41: Delete a User Account (Admin)

**Actor(s):** Admin (with canManageUsers permission)

**Description:** An admin permanently deletes a member's account from both Firebase Authentication and Firestore, removing all their data from the platform.

**Preconditions**
- Admin is logged in with canManageUsers permission
- The target user exists in the system
- Admin is not attempting to delete their own account

**Basic Flow**
1. Admin locates the target user in the Manage Users table
2. Admin clicks "Delete" on the user row
3. System displays a confirmation dialog: "Are you sure you want to permanently delete this user? This action cannot be undone."
4. Admin confirms deletion
5. System calls a Cloud Function to delete the user's Firebase Authentication account
6. System deletes the user's Firestore document and all associated subcollections
7. System logs the action in activityLogs (type: "admin_delete_user")
8. System removes the user from the Manage Users table
9. System displays: "User account deleted successfully."

**Alternative Flows**
- **4a.** Admin clicks "Cancel":
  - System dismisses the dialog; no deletion occurs
- **5a.** Deletion fails (e.g., Cloud Function error):
  - System displays error: "Unable to delete user. Please try again."
  - No partial deletion is committed

**Postconditions**
- User's Firebase Authentication account is permanently deleted
- User's Firestore data is permanently removed
- Action is recorded in the activity log
- Deleted user can no longer log in to the platform

---

## Use Case 42: Grant Admin Access and Set Permissions

**Actor(s):** Admin (with canManageAdmins permission)

**Description:** An admin promotes a regular member to admin status and selects which of the seven administrative permissions they should hold.

**Preconditions**
- Granting admin is logged in with canManageAdmins permission
- The target user is currently a regular member (isAdmin = false)

**Basic Flow**
1. Admin locates the target user in the Manage Users table
2. Admin clicks "Make Admin" or the promote option on the user row
3. System displays a first confirmation dialog: "Are you sure you want to grant admin access to [Name]?"
4. Admin confirms
5. System displays a permissions selection modal with checkboxes for the 7 available permission types:
   - canManageUsers (edit/delete users)
   - canManageContent (moderate posts/comments)
   - canViewLogs (view activity logs)
   - canManageAdmins (manage admin roles and permissions)
   - canViewStats (view dashboard statistics)
   - canSendAnnouncements (send broadcast messages)
   - canExportData (export member data to Excel)
6. Admin checks the desired permissions
7. Admin clicks "Confirm"
8. System sets isAdmin = true and saves the selected adminPermissions object on the user's Firestore document
9. System logs the action in activityLogs
10. System displays: "[Name] is now an admin with the selected permissions."

**Alternative Flows**
- Admin clicks "Cancel" at any step:
  - System dismisses the flow; no changes are saved
- **6a.** Admin confirms without selecting any permissions:
  - System may warn: "No permissions selected. The admin will have no access. Are you sure?"

**Postconditions**
- User's isAdmin flag is set to true in Firestore
- User's adminPermissions object reflects the selected permissions
- User can now access admin features matching their assigned permissions
- Action is recorded in the activity log

---

## Use Case 43: Edit Admin Permissions

**Actor(s):** Admin (with canManageAdmins permission)

**Description:** An admin updates the permission set of an existing admin, enabling or disabling individual permissions.

**Preconditions**
- Editing admin is logged in with canManageAdmins permission
- The target user is already an admin (isAdmin = true)

**Basic Flow**
1. Admin locates the target admin in the Manage Users table (admins are visually marked with an admin badge)
2. Admin clicks "Edit Permissions" on the admin user row
3. System displays a permissions modal showing all 7 permission checkboxes with the user's current permissions pre-selected
4. Admin toggles the desired permission checkboxes on or off
5. Admin clicks "Save"
6. System updates the adminPermissions object in the user's Firestore document
7. System logs the action in activityLogs
8. System closes the modal and reflects the permission changes in the table

**Alternative Flows**
- Admin clicks "Cancel":
  - System closes the modal without saving changes

**Postconditions**
- Target admin's permissions are updated in Firestore
- Updated permissions take effect immediately on the target admin's next action
- Action is recorded in the activity log

---

## Use Case 44: Revoke Admin Access

**Actor(s):** Admin (with canManageAdmins permission)

**Description:** An admin removes admin status and all associated permissions from an existing admin, reverting them to a regular member.

**Preconditions**
- Revoking admin is logged in with canManageAdmins permission
- The target user is currently an admin (isAdmin = true)
- Admin is not attempting to revoke their own access

**Basic Flow**
1. Admin locates the target admin in the Manage Users table
2. Admin clicks "Revoke Admin" on the admin user row
3. System displays a confirmation dialog: "Are you sure you want to remove admin access from [Name]? They will lose all permissions immediately."
4. Admin confirms
5. System sets isAdmin = false and adminPermissions = {} on the user's Firestore document
6. System logs the action in activityLogs
7. System displays: "[Name]'s admin access has been revoked."

**Alternative Flows**
- **4a.** Admin clicks "Cancel":
  - System dismisses the dialog; no changes are made
- **3a.** Target is the only remaining admin:
  - System warns: "This is the last admin account. Revoking access will leave the platform without an admin."

**Postconditions**
- Target user's isAdmin is false and adminPermissions is empty in Firestore
- Target user can no longer access any admin features
- Action is recorded in the activity log

---

## Use Case 45: View Activity Logs

**Actor(s):** Admin (with canViewLogs permission)

**Description:** An admin reviews the platform's audit trail of user actions, filterable by actor name or event type.

**Preconditions**
- Admin is logged in with canViewLogs permission

**Basic Flow**
1. Admin navigates to the Admin section and selects "Activity Logs"
2. System retrieves the 200 most recent activity log entries from the Firestore activityLogs collection
3. System displays a table with columns: event type, actor name, timestamp, details
4. Admin types in the filter field to search by actor name
5. Admin selects an event type filter (e.g., "login", "request_sent", "admin_delete_post")
6. System filters the displayed results in real time

**Alternative Flows**
- **2a.** No activity logs exist:
  - System displays: "No activity recorded yet."
- **5a.** Filter yields no matching logs:
  - System displays: "No logs found matching your filter."
- Admin needs logs older than the 200 most recent:
  - System only shows 200 entries; older logs are not accessible in this view

**Postconditions**
- Admin has reviewed the activity log
- No data is modified

---

## Use Case 46: Manage Community Content (Admin)

**Actor(s):** Admin (with canManageContent permission)

**Description:** An admin reviews all community posts and their comments in a dedicated management table, with the ability to search, expand comments, pin posts, and remove content.

**Preconditions**
- Admin is logged in with canManageContent permission

**Basic Flow**
1. Admin navigates to the Admin section and selects "Manage Content"
2. System retrieves all posts from Firestore and displays them in a searchable table
3. Each row shows: author name, post text (truncated), date created, comment count, and action buttons
4. Admin types in the search bar to filter posts by content or author name
5. Admin clicks "Expand" on a post row to view all of its comments inline
6. Admin reviews post and comment content for policy violations
7. Admin takes moderation action (delete post, delete comment, or pin post)

**Alternative Flows**
- **2a.** No posts exist:
  - Table displays: "No posts found."
- Admin wants to delete a post:
  - Follows Use Case 16 (Delete a Post, admin flow)
- Admin wants to delete a comment:
  - Follows Use Case 14 (Delete a Comment, admin flow)
- Admin wants to pin a post:
  - Follows Use Case 47 (Pin or Unpin a Post)

**Postconditions**
- Admin has an overview of all community content
- Any moderation actions taken are reflected immediately in the feed and logged in activityLogs

---

## Use Case 47: Pin or Unpin a Post

**Actor(s):** Admin (with canManageContent permission)

**Description:** An admin pins a post so it appears at the top of the community feed for all members, or unpins a previously pinned post.

**Preconditions**
- Admin is logged in with canManageContent permission
- The post exists in Firestore

**Basic Flow**
1. Admin locates the post in the community feed or in the Manage Content table
2. Admin clicks the "Pin" option on the post
3. System sets the post's isPinned flag to true in Firestore
4. System moves the post to the top of the community feed above all non-pinned posts

**Alternative Flows**
- Post is already pinned (unpin):
  - Admin clicks "Unpin" on the post
  - System sets isPinned = false
  - Post returns to its chronological position in the feed

**Postconditions**
- Post's isPinned flag is updated in Firestore
- Pinned post appears at the top of the community feed for all members (or is removed from the pin position if unpinned)

---

## Use Case 48: View and Resolve Content Reports

**Actor(s):** Admin

**Description:** An admin reviews reports submitted by members about inappropriate posts or users, then marks each report as resolved or dismissed.

**Preconditions**
- Admin is logged in
- At least one report exists in the Firestore reports collection

**Basic Flow**
1. Admin navigates to the Admin section and selects "Reports"
2. System retrieves all report documents from Firestore ordered by date, newest first
3. System displays a table showing: reporter name, reported content (user or post), reason, submission date, and current status
4. Admin clicks on a report to view its full details
5. Admin reviews the reason and examines the linked content
6. Admin takes one of two actions:
   - Clicks "Resolve" if the content violates policy (and may separately delete the content)
   - Clicks "Dismiss" if the report is unfounded
7. System updates the report's status field in Firestore to "resolved" or "dismissed"
8. System reflects the updated status in the table

**Alternative Flows**
- **2a.** No reports exist:
  - System displays: "No reports at this time."
- **6a.** Admin wants to delete the reported content before resolving:
  - Admin uses Use Case 16 (delete post) or Use Case 14 (delete comment)
  - Admin returns to Reports and marks the report as resolved

**Postconditions**
- Report status is updated to "resolved" or "dismissed" in Firestore
- Admin has completed the moderation review

---

## Use Case 49: Manage Slideshow

**Actor(s):** Admin

**Description:** An admin manages the community announcement slideshow displayed on the home dashboard by uploading, captioning, reordering, or removing banner images.

**Preconditions**
- Admin is logged in

**Basic Flow**
1. Admin navigates to the Admin section and selects "Manage Slideshow"
2. System retrieves the current slideshow configuration from Firestore siteSettings.slideshow
3. System displays the current banner images with captions in their display order
4. Admin clicks "Add Image" and selects an image file
5. System uploads the image to Firebase Storage
6. System adds the image's download URL and storagePath to the slideshow images array in Firestore
7. Admin types a caption for the new image
8. Admin drags and drops images to reorder them
9. System saves the updated order and captions to Firestore
10. System displays: "Slideshow updated."

**Alternative Flows**
- **4a.** Image file is too large or in an unsupported format:
  - System displays an error and does not upload the file
- Admin deletes an existing image:
  - System removes the image's entry from the Firestore array and deletes it from Firebase Storage
- Admin removes all images:
  - Slideshow section is hidden on the home dashboard until new images are added

**Postconditions**
- Slideshow configuration is updated in Firestore siteSettings collection
- Updated images and order are reflected immediately on the home dashboard for all members

---

## Use Case 50: Export Members to Excel

**Actor(s):** Admin (with canExportData permission)

**Description:** An admin exports selected member profile fields to a downloadable Excel (.xlsx) file.

**Preconditions**
- Admin is logged in with canExportData permission
- At least one member is registered in the system

**Basic Flow**
1. Admin navigates to the Admin section and selects "Export Members"
2. System displays an export modal listing all available fields: name, email, phone, region, city, profession, employment sectors, bio, help areas, social links, etc.
3. Admin checks the fields to include in the export
4. Admin clicks "Export"
5. System queries Firestore for all user documents
6. System generates an Excel (.xlsx) file with one row per member containing only the selected fields
7. System triggers a file download in the browser named: "Members_Export_[Date].xlsx"

**Alternative Flows**
- **3a.** Admin selects no fields:
  - System prevents export and shows: "Please select at least one field to export."
- Admin clicks "Cancel":
  - System closes the modal without generating a file

**Postconditions**
- Admin has downloaded an Excel file containing member data for the selected fields
- No data is modified in Firestore

---

## Use Case 51: Import Members from Excel

**Actor(s):** Admin (with canManageUsers permission)

**Description:** An admin bulk-imports member records from an Excel (.xlsx) file, creating directory-only user profiles (no login credentials) for each valid, non-duplicate row.

**Preconditions**
- Admin is logged in with canManageUsers permission
- Admin has a properly formatted .xlsx file with member data

**Basic Flow**
1. Admin navigates to the Admin section and selects "Import Members"
2. System displays an import interface with a file upload area
3. Admin clicks "Upload" and selects the .xlsx file
4. System reads and parses the Excel file row by row
5. System validates each row: checks for required fields (name, email), valid email format, and duplicate emails
6. System creates a Firestore user document (directory record only, no Firebase Auth account) for each valid, non-duplicate row
7. System displays an import summary: total rows processed, records created, rows skipped (duplicates), rows with errors
8. System displays: "Import complete. [X] members added, [Y] skipped, [Z] errors."

**Alternative Flows**
- **3a.** File is not a valid .xlsx format:
  - System displays error: "Please upload a valid Excel (.xlsx) file."
- **5a.** Row is missing required fields:
  - Row is skipped and counted in the errors tally
- **5b.** Email already exists in the system:
  - Row is skipped (not overwritten) and counted in the skipped tally
- Admin clicks "Cancel":
  - System discards the file; no records are created

**Postconditions**
- New member directory records are created in Firestore for all valid, non-duplicate rows
- Imported profiles are directory entries only — these members cannot log in until they complete self-registration
- Admin receives a summary of the import results