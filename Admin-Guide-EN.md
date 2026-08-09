# Admin Guide — English / מדריך אדמין אנגלית

> This guide is for **YWP staff members** with admin access to BogrotNet.  
> For the admin guide in Hebrew see [[Admin-Guide-HE]].  
> For the member guide see [[Member-Guide-EN]] (English) or [[Member-Guide-HE]] (Hebrew).

---

> **How to add screenshots to this page:**  
> Open this page on GitHub → click the ✏️ pencil (Edit) button → drag your screenshot image directly into the text box → GitHub uploads it for you and inserts the link → click **Save Page**.

---

## Table of Contents

1. [What is an Admin?](#1-what-is-an-admin)
2. [What Admins Can and Cannot See](#2-what-admins-can-and-cannot-see)
3. [Adding an Admin](#3-adding-an-admin)
4. [Removing an Admin](#4-removing-an-admin)
5. [Admin Permissions — What Each One Does](#5-admin-permissions--what-each-one-does)
6. [Users Tab — Managing Members](#6-users-tab--managing-members)
7. [Posts Tab — Moderating Content](#7-posts-tab--moderating-content)
8. [Reports Tab](#8-reports-tab)
9. [Blacklist Tab](#9-blacklist-tab)
10. [Activity Log](#10-activity-log)
11. [Statistics Tab](#11-statistics-tab)
12. [Slideshow / Homepage Banner](#12-slideshow--homepage-banner)

---

## 1. What is an Admin?

An **admin** is a BogrotNet member who has been given extra powers by another admin. Admins see an **Admin** section in the navigation bar that regular members cannot see.

There are two types:
- **Full Admin** — can access and do everything in the admin panel
- **Scoped Admin** — can only access specific tabs you enable for them (e.g. only Statistics, or only Reports)

Every admin is still a regular member — they have a profile, can post, chat, etc.

---

## 2. What Admins Can and Cannot See

### ✅ Admins CAN see:
- All member profiles (name, city, profession, bio, help topics)
- All posts and comments on the community feed
- All help posts and help requests
- Who signed up, when, and their activity history
- Reports submitted by members
- Statistics and graphs about the community
- The blacklist of blocked emails

### ❌ Admins CANNOT see:
- **Private messages (DMs)** between members — these are completely private
- **Passwords** — these are never stored anywhere visible
- **Private notes** members write about each other

---

## 3. Adding an Admin

1. Go to the **Admin** section in the navigation bar
2. Click the **Users** tab
3. Find the member you want to make an admin — use the search box if needed
4. Click **Edit** on their row
5. Find the toggle that says **"Is Admin"** → turn it **ON**
6. Choose which permissions they should have (see section 5)
7. Click **Save**

The person will see the Admin panel in their navigation bar the next time they open the site.

![Admin > Users tab — member list with "Make Admin" button in the Actions column](images/admin-users-make-admin.png)

---

## 4. Removing an Admin

1. Go to **Admin** → **Users** tab
2. Find the admin → click **Edit**
3. Find the **"Is Admin"** toggle → turn it **OFF**
4. Click **Save**

Their admin access is removed immediately.

![Admin > Users tab — "Edit User", "Make Admin", and "Delete" buttons for each member](images/admin-users-edit.png)

---

## 5. Admin Permissions — What Each One Does

Even after you turn on "Is Admin", the person starts with **no permissions**. You must turn on each permission separately.

| Permission | What it lets the admin do |
|------------|--------------------------|
| **Manage Users** | View all members, edit their info, delete accounts, import from Excel, export to Excel, promote or demote other admins |
| **Manage Content** | Delete any post or comment, even ones that aren't theirs |
| **View Logs** | See the Activity Log tab — who signed up, logged in, posted, commented, etc. |
| **Export Data** | Download the full member list as an Excel (.xlsx) file |
| **View Reports** | See the Reports tab — read complaints from members and resolve or dismiss them |
| **Manage Blacklist** | Add or remove email addresses from the permanent block list |
| **View Statistics** | See the Statistics tab — charts and numbers about community growth and activity |
| **Manage Slideshow** | Upload, reorder, or delete images on the homepage banner |
| **Manage Permissions** | Change other admins' permission flags (give this only to senior staff) |

![Set Admin Permissions modal — choose exactly which parts of the admin panel this person can access](images/admin-perms-annotated.png)

---

## 6. Users Tab — Managing Members

Go to **Admin** → **Users**

### What you see
A searchable table with all registered members. Columns: name, email, city, registration date, verified status, admin status.

![Admin > Users tab — all 40 registered members with their status and join date](images/admin-users.png)

### Searching for a member
- Type a name or email in the search box → the list filters automatically

![Admin > Users tab — search by name or email, filter by Admins Only / Online Now / Pending / Blacklisted](images/admin-users-search.png)

### Editing a member's info
1. Click **Edit** on any row
2. Change: name, email, city, profession, sector, bio, or admin settings
3. Click **Save**

> Note: If you change their email here, their login email also changes.

![Admin > Users tab — click "Edit User" on any member to modify their details](images/admin-users-edit.png)

### Deleting a member
1. Click **Edit** on the member → scroll down → click **Delete**  
   OR click **Delete** directly on their row
2. A confirmation message appears — click **Confirm**
3. The account is **permanently deleted** — this cannot be undone

![Admin > Users tab — "Delete" button permanently removes the account](images/admin-users-delete.png)

### Importing members from an Excel file
1. Click **Import** at the top of the Users tab
2. Download the template file if you need to see the column format
3. Upload your .xlsx file
4. Review the preview — it shows exactly which accounts will be created or updated
5. Click **Confirm Import**

![Admin > Data tab — "Upload Excel" button for importing member data from a spreadsheet](images/admin-data-upload.png)

### Exporting the member list
Click **Export** at the top of the Users tab → a .xlsx file downloads to your computer with all member data.

![Admin > Data tab — "Download Excel" button exports all member data to a .xlsx file](images/admin-data-download.png)

---

## 7. Posts Tab — Moderating Content

Go to **Admin** → **Posts**

You can see all posts from all members.

### Deleting a post
1. Find the post (scroll or search)
2. Click **Delete** → confirm
3. The post and all its comments are permanently removed

### When to delete a post
- It's harassment, spam, or inappropriate content
- A member reported it and after reviewing you agree it should come down
- It's a test post or duplicate

![Admin > Posts tab — all 7 posts with Author, Content, Pin, and Delete actions](images/admin-posts-annotated.png)

---

## 8. Reports Tab

Go to **Admin** → **Reports**

When a member clicks **Report** on a post, it appears here.

### What you see for each report
- Who submitted the report and when
- The post that was reported (with the content)
- The reason they gave

### What to do with a report

| Action | When to use it |
|--------|---------------|
| **Resolve** | You looked at it and took action (deleted the post, warned the user, etc.) |
| **Dismiss** | You looked at it and decided no action is needed |

![Admin > Reports & Blacklist tab — pending reports with Mark Resolved, Dismiss, Delete, and Convo buttons](images/admin-reports-annotated.png)

---

## 9. Blacklist Tab

Go to **Admin** → **Blacklist**

The blacklist prevents specific email addresses from creating or accessing an account — even if they already had one.

### Adding an email to the blacklist
1. Click **+ Add**
2. Type the email address → click **Save**

Anyone using that email is immediately blocked from the site.

![Admin > Reports & Blacklist tab — pending reports with Mark Resolved, Dismiss, Delete, and Convo buttons](images/admin-reports-annotated.png)

### Removing an email from the blacklist
1. Find the email in the list
2. Click **Remove** → confirm

They can register and log in again after being removed.

![Admin > Reports & Blacklist tab — Blacklist section where you can block specific email addresses](images/admin-reports-annotated.png)

---

## 10. Activity Log

Go to **Admin** → **Activity Log**

A full record of everything that happens in the system, in order from newest to oldest.

### What is logged

| Action | Is it logged? |
|--------|--------------|
| Member signed up | ✅ Yes |
| Member logged in | ✅ Yes |
| Profile updated | ✅ Yes |
| Post created | ✅ Yes |
| Post deleted | ✅ Yes |
| Comment added | ✅ Yes |
| Help post created | ✅ Yes |
| Help request sent | ✅ Yes |
| Report submitted | ✅ Yes |
| Admin actions | ✅ Yes |
| Private messages (DMs) | ❌ No — private |

### How to use it
- Search by name or email to see one person's history
- Each row shows: who did it, what they did, when

![Admin > Activity Logs tab — 121 entries showing who did what and when](images/admin-actlog-annotated.png)

---

## 11. Statistics Tab

Go to **Admin** → **Statistics**

### What's available
- Total number of registered members
- Verified vs. unverified members
- Members who were active in the last 7 days / 30 days
- Total posts, comments, and help requests ever
- Charts broken down by: profession, city, region, sector, academic institution

### How to use it
- Share the charts with funders or stakeholders as evidence of community activity
- See which cities have the most graduates (useful for planning local events)
- Track growth over time

![Admin > Data tab — region distribution pie chart and new members over time graph](images/admin-data.png)

---

## 12. Slideshow / Homepage Banner

Go to **Admin** → **Slideshow**  
*(Requires the "Manage Slideshow" permission)*

The homepage shows a rotating image slideshow to visitors before they log in.

### Uploading a new image
1. Click **+ Upload Image**
2. Pick a JPG or PNG file from your computer (up to 10 MB)
3. The image appears in the slideshow immediately

### Reordering images
- **Drag** an image to move it to a different position in the list

### Deleting an image
- Click **Delete** on the image → confirm

Changes go live on the site right away — no restart needed.

![Admin > Slideshow tab — upload images, drag to reorder, preview the homepage banner on the right](images/admin-slideshow-annotated.png)
