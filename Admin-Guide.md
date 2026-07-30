# Admin Guide / מדריך לאדמין

This guide is for YWP staff members with admin access to BogrotNet.  
For the member guide see [[User-Guide]].

---

## Table of Contents

1. [What is an Admin?](#1-what-is-an-admin)
2. [What Admins Can and Cannot See](#2-what-admins-can-and-cannot-see)
3. [How to Add or Remove an Admin](#3-how-to-add-or-remove-an-admin)
4. [Admin Permissions — Full Breakdown](#4-admin-permissions--full-breakdown)
5. [Users Tab — Managing Members](#5-users-tab--managing-members)
6. [Posts Tab — Content Moderation](#6-posts-tab--content-moderation)
7. [Reports Tab](#7-reports-tab)
8. [Blacklist Tab](#8-blacklist-tab)
9. [Activity Log](#9-activity-log)
10. [Statistics Tab](#10-statistics-tab)
11. [Admin Permissions Tab](#11-admin-permissions-tab)
12. [Slideshow / Homepage Banner](#12-slideshow--homepage-banner)

---

## 1. What is an Admin?

An admin is a BogrotNet member whose account has been granted elevated permissions by another admin. Admins see an **Admin** section in the navigation bar that regular members cannot access.

There are two levels:
- **Full Admin** — access to everything in the admin panel
- **Scoped Admin** — access only to the specific tabs that were enabled for them (e.g. only Statistics, or only Reports)

Every admin is still a regular member too — they have a profile, can post to the feed, chat, etc.

---

## 2. What Admins Can and Cannot See

### Admins CAN see:
- All member profiles (name, city, profession, bio, help topics)
- All posts and comments on the community feed
- All help posts and help requests
- Activity logs (who did what and when)
- Reports submitted by members
- Statistics and analytics
- The blacklist

### Admins CANNOT see:
- **Private contact information** (phone numbers and emails) of members unless specifically stored in the public profile — contact details live in a private sub-collection that only the member themselves can read
- **Private chat messages** between members — DMs are not accessible from the admin panel
- **Private notes** members write about each other
- **Passwords** — these are managed by Firebase Authentication and are never stored or visible

---

## 3. How to Add or Remove an Admin

### Adding an Admin
1. Open the **Admin** panel → **Users** tab
2. Search for the member you want to promote
3. Click **Edit** on their row
4. Scroll to the **Role** section → toggle **"Is Admin"** to ON
5. Set the specific permissions you want them to have (see section 4)
6. Click **Save**

The member will see the Admin section in their nav bar on their next page load.

### Removing an Admin
1. Admin panel → **Users** tab → find the admin → **Edit**
2. Toggle **"Is Admin"** to OFF
3. Click **Save**

Their admin access is removed immediately.

> 📸 _Screenshot: Edit user modal with admin toggle_

---

## 4. Admin Permissions — Full Breakdown

Each admin can be given a combination of the following permissions. You set these when editing a user's profile.

| Permission | What it allows |
|------------|---------------|
| **Manage Users** | View all members, edit their profiles, delete accounts, import from Excel, export to Excel, promote/demote admins |
| **Manage Content** | Delete any post or comment from the community feed, even posts that are not theirs |
| **View Logs** | Access the Activity Log tab — see who signed up, logged in, posted, commented, sent requests, etc. |
| **Export Data** | Download the full member list as an Excel file |
| **View Reports** | See the Reports tab — read reports submitted by members and resolve or dismiss them |
| **Manage Blacklist** | Add email addresses to the blacklist (permanently blocking them from registering) and remove them |
| **View Statistics** | Access the Statistics tab — graphs and counts of members, activity, professions, cities, etc. |
| **Manage Slideshow** | Upload, reorder, and delete images in the homepage banner slideshow |
| **Manage Permissions** | Edit other admins' permission flags (only full admins should have this) |

> A new admin starts with **no permissions** even after the "Is Admin" toggle is turned on. You must explicitly enable each permission you want them to have.

> 📸 _Screenshot: Admin permissions panel on a user's edit screen_

---

## 5. Users Tab — Managing Members

### Viewing All Members
Admin panel → **Users** tab shows a searchable, filterable table of all registered members.

Columns shown: name, email, city, registration date, verification status, admin status.

### Searching and Filtering
- Search by name or email using the search box
- Filter by: verified / unverified, admin / member, active / inactive

### Editing a Member
1. Click **Edit** on any row
2. Update: name, email, city, profession, sector, bio, permissions, admin status
3. Click **Save**

> Note: Changing a member's email here also updates their Firebase Authentication login email.

### Deleting a Member
1. Click **Delete** on the member's row (or inside the Edit modal)
2. Confirm the deletion
3. This permanently removes them from Firebase Authentication AND Firestore — the account cannot be recovered

### Importing Members from Excel
1. Users tab → **Import**
2. Download the template if needed to see the expected column format
3. Upload your .xlsx file
4. Review the preview — it shows which rows will be created/updated
5. Click **Confirm Import**

Each imported row becomes a member account. If the email already exists, the existing account is updated.

### Exporting the Member List
Users tab → **Export** → downloads a .xlsx file with all current members and their profile data.

> 📸 _Screenshot: Users tab with member list_

> 📸 _Screenshot: Edit user modal_

> 📸 _Screenshot: Import Excel screen_

---

## 6. Posts Tab — Content Moderation

Admin panel → **Posts** tab shows all community feed posts.

### Deleting a Post
1. Find the post (scroll or search)
2. Click **Delete** → confirm
3. The post and all its comments are permanently removed

### When to Delete a Post
- Violates community guidelines (harassment, spam, inappropriate content)
- Member-submitted report was reviewed and the content should be removed
- Duplicate or test posts

> 📸 _Screenshot: Admin Posts tab_

---

## 7. Reports Tab

When members click **Report** on a post or user, it appears here.

### Reviewing a Report
Each report shows:
- **Who reported** it and when
- **What was reported** (the post content or user)
- **Reason** given by the reporter

### Actions
| Action | What it does |
|--------|-------------|
| **Resolve** | Marks the report as handled (use after deleting the content or taking action) |
| **Dismiss** | Closes the report without action (use if the report is unfounded) |

> 📸 _Screenshot: Reports tab_

---

## 8. Blacklist Tab

The blacklist is a list of email addresses that are permanently blocked from creating an account.

### Adding to the Blacklist
1. Admin panel → **Blacklist** tab
2. Click **+ Add**
3. Enter the email address → **Save**

Anyone who tries to register or log in with that email will be blocked immediately, even if they already have an account.

### Removing from the Blacklist
1. Find the email in the list
2. Click **Remove** → confirm

This un-blocks the address and allows registration again.

> 📸 _Screenshot: Blacklist tab_

---

## 9. Activity Log

Admin panel → **Activity Log** tab gives a full chronological record of actions taken in the system.

### What's Logged

| Action | Logged |
|--------|--------|
| User signed up | Yes |
| User logged in | Yes |
| Profile updated | Yes |
| Post created | Yes |
| Post deleted | Yes |
| Comment added | Yes |
| Help post created | Yes |
| Help request sent | Yes |
| Report submitted | Yes |
| Admin actions (delete user, etc.) | Yes |
| Private messages | No — DMs are private |

### Using the Log
- Scroll or search by name/email to see a specific member's activity
- Each entry shows: who, what action, timestamp

This log is useful for investigating issues, verifying activity, and auditing admin actions.

> 📸 _Screenshot: Activity Log tab_

---

## 10. Statistics Tab

Admin panel → **Statistics** tab shows analytics about the community.

### Available Stats
- Total registered members
- Members verified vs. unverified
- Members active in the last 7 days / 30 days
- Total posts, comments, help requests
- **Breakdowns by:** profession, city, region, sector, religious identity, academic institution

### Using Statistics
- Useful for reporting to stakeholders or funders
- Shows which areas have the most graduates (useful for planning local events)
- Helps identify inactive members for outreach

> 📸 _Screenshot: Statistics tab with charts_

---

## 11. Admin Permissions Tab

Admin panel → **Permissions** tab (only visible to admins with the "Manage Permissions" flag).

Use this to review and adjust permission flags across all admin accounts without having to go into each user's edit screen.

> 📸 _Screenshot: Permissions overview tab_

---

## 12. Slideshow / Homepage Banner

The homepage shows a rotating image slideshow (visible before login on the landing page).

### Managing Slideshow Images
Admin panel → **Slideshow** tab (requires "Manage Slideshow" permission)

1. Click **+ Upload Image** → pick an image file (JPG/PNG, up to 10 MB)
2. Images appear in order in the slideshow
3. **Drag** to reorder them
4. Click **Delete** on an image to remove it

Changes go live on the site immediately.

> 📸 _Screenshot: Slideshow management tab_
