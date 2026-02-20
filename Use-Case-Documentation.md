## System Actors

- Graduate (New User)
- Graduate (Logged-in User)
- Admin


## Use-Case UML
<img width="1012" height="481" alt="Screenshot 2026-02-17 214022" src="https://github.com/user-attachments/assets/b1f27183-8b55-4bad-b733-fe0b67d596bb"/>

### Short Explanation

The Use Case Diagram illustrates the main interactions between the two system actors: **Graduate** and **Admin**.

The **Graduate** can register, log in, complete the onboarding form, manage their profile, search for other graduates, and view or respond to help requests.

The **Admin** is responsible for managing graduate profiles, importing data, editing signup forms, approving registrations, managing events, and viewing system statistics.

Some use cases include internal processes such as **Validate Credentials** during login and **Send Notifications** during event management.

The diagram represents the functional scope of the Alumni Networking & Support System and defines clear role-based access to system features.
## System Actors

- Graduate
- Admin


# Use Case Templates

## Use Case 1: Search for Graduate

**Actor(s):** Graduate (logged in)

**Description:** A logged-in graduate searches for other graduates by field, expertise, or help needed.

### Preconditions
- Graduate is logged in to the system
- There are approved graduate profiles in the Centralized Alumni Data database

### Basic Flow
1. Graduate navigates to the "Search for Graduate" page
2. System displays search interface with keyword input field and filter options
3. Graduate enters search keywords (e.g., "marketing", "legal advice", "accounting")
4. Graduate clicks "Search"
5. System queries the Centralized Alumni Data database
6. System retrieves matching graduate profiles based on field/expertise
7. System displays up to 20 results per page showing: name, field, expertise areas
8. Graduate clicks on a profile to view full details
9. System displays complete profile with contact options (WhatsApp link, email address)
10. Graduate clicks WhatsApp or email to connect directly

### Alternative Flows
- **6a. No results found:**
  - System displays message: "No graduates found matching your search. Try different keywords."
- **6b. More than 20 results:**
  - System displays first 20 results with pagination controls
  - Graduate can click "Next" to view more results

### Postconditions
- Search results are displayed to the graduate
- Graduate can contact other graduates directly via displayed contact information

---

## Use Case 2: Manage Graduate Profile

**Actor(s):** Graduate (logged in) OR Admin

**Description:** A graduate edits their own profile information, or an admin edits any graduate's profile.

### Preconditions
- Graduate is logged in to the system (for self-editing) OR Admin is logged in (for editing any profile)
- Graduate has completed the initial onboarding form

### Basic Flow (Graduate editing own profile)
1. Graduate navigates to "Manage Graduate Profile" page
2. System retrieves the graduate's current profile data from Centralized Alumni Data
3. System displays the profile in editable form with all fields (name, email, phone, field, expertise, areas of interest, bio, etc.)
4. Graduate updates desired fields (e.g., adds new expertise area, updates phone number, changes availability status)
5. Graduate clicks "Save Changes"
6. System validates the updated information
7. System updates the profile in Centralized Alumni Data
8. System sends notification confirming the changes
9. System displays success message: "Profile updated successfully."

### Alternative Flows
- **6a. Email address is changed to one that already exists:**
  - System displays error: "This email is already in use by another graduate."
  - Graduate must use a different email or keep the current one
- **6b. Required field is cleared:**
  - System displays error: "This field is required and cannot be empty."
  - Graduate re-enters information
- **1a. Admin editing a graduate's profile:**
  - Admin navigates to graduate management section
  - Admin searches for and selects a specific graduate
  - System displays that graduate's profile in editable form
  - Admin makes changes and clicks "Save"
  - System updates the profile in Centralized Alumni Data
  - System sends email to the graduate notifying them of the profile changes made by admin
- **4a. Graduate wants to cancel changes:**
  - Graduate clicks "Cancel"
  - System discards unsaved changes
  - System returns to profile view with original data

### Postconditions
- Graduate's profile is updated in Centralized Alumni Data
- Updated information is immediately reflected in search results
- If areas of interest changed, future event notifications will match the new interests

---

## Use Case 3: Sign Up as Graduate

**Actor(s):** Graduate (new user)

**Description:** A new graduate registers for an account and gains immediate access to the system.

### Preconditions
- The graduate is not already registered in the system
- The signup form has been configured by an admin with required and optional fields

### Basic Flow
1. Graduate navigates to the web application
2. Graduate clicks "Sign up as Graduate"
3. System displays the signup form with admin-configured fields:
   - **Required:** first name, last name, email, phone, password
   - **Optional:** field/expertise, areas of interest, bio, years of experience, availability to help, LinkedIn profile, etc.
4. Graduate fills in all required fields and any desired optional fields
5. Graduate submits the form
6. System validates the input (email format, phone format, password requirements, no duplicate email)
7. System creates a new graduate account with "active" status
8. System encrypts and stores the password using bcrypt
9. System stores all profile data (required and optional) in the Centralized Alumni Data database
10. System sends a welcome email to the graduate with login confirmation
11. System automatically logs the graduate in
12. System redirects graduate to their profile dashboard
13. System displays success message: "Welcome! Your account has been created successfully."

### Alternative Flows
- **6a. Email already exists in the system:**
  - System displays error: "This email is already registered. Please log in or use a different email."
  - Graduate must use a different email or proceed to login
- **6b. Required fields are missing:**
  - System highlights missing required fields in red
  - Graduate completes the missing information and resubmits
- **6c. Password doesn't meet requirements:**
  - System displays error: "Password must be at least 8 characters with uppercase, lowercase, and number."
  - Graduate enters a valid password and resubmits

### Postconditions
- New graduate account is created in Centralized Alumni Data with "active" status
- Graduate is logged in and can immediately access all system features
- Graduate profile is searchable by other graduates
- All submitted data (required and optional) is stored in the profile

---

## Use Case 4: View and Respond to Graduate Help Request

**Actor(s):** Graduate (receiving the help request)

**Description:** A graduate views help requests from other graduates and decides whether to accept or reject them. Accepting reveals their contact information to the requester.

### Preconditions
- Graduate is logged in to the system
- Another graduate has sent a help request to this graduate

### Basic Flow
1. Graduate logs in to the system
2. System displays notification badge showing number of pending help requests
3. Graduate clicks "View Graduate Requests" or the notification icon
4. System retrieves all help requests sent to this graduate from Centralized Alumni Data
5. System displays list of requests showing: sender name, request subject/topic, date sent, status (pending/accepted/rejected)
6. Graduate clicks on a specific pending request to view details
7. System displays full request information:
   - Sender's name and basic profile info (field, expertise)
   - Request topic/subject
   - Detailed message/description of help needed
   - Date and time sent
   - Two action buttons: "Accept" and "Reject"
8. Graduate reviews the request
9. Graduate clicks "Accept"
10. System updates request status to "accepted" in Centralized Alumni Data
11. System reveals the accepting graduate's contact information (phone number, email, WhatsApp link) to the requesting graduate
12. System sends notification email to the requesting graduate: "[Graduate Name] has accepted your help request. Contact details: [Phone], [Email]"
13. System displays confirmation message to accepting graduate: "Request accepted. Your contact information has been shared with [Requester Name]."

### Alternative Flows
- **4a. No help requests exist:**
  - System displays message: "You have no help requests at this time."
- **9a. Graduate clicks "Reject":**
  - System displays confirmation dialog: "Are you sure you want to reject this request?"
  - Graduate confirms rejection
  - System updates request status to "rejected" in Centralized Alumni Data
  - System sends notification to requesting graduate: "[Graduate Name] is unable to help with your request at this time."
  - System does NOT reveal any contact information
  - System displays message: "Request rejected. Your contact information remains private."

### Postconditions (Accept)
- Request status is changed to "accepted"
- Accepting graduate's contact information (phone, email) is visible to the requesting graduate
- Requesting graduate receives email notification with contact details
- Request remains in system history with "accepted" status

### Postconditions (Reject)
- Request status is changed to "rejected"
- Accepting graduate's contact information remains private
- Requesting graduate receives notification of rejection (no contact info shared)
- Request remains in system history with "rejected" status

---

## Use Case 5: View System Statistics

**Actor(s):** Admin

**Description:** Admin views real-time system statistics and analytics through an interactive dashboard to monitor system usage and graduate engagement.

### Preconditions
- Admin is logged in to the system
- System has been operational and contains graduate data and activity logs

### Basic Flow
1. Admin navigates to "View System Statistics" page
2. System retrieves current data from Centralized Alumni Data and activity logs
3. System displays statistics dashboard with the following metrics:
   - **Total Graduates:** Total number of registered graduates
   - **New Registrations:** Number of new graduates registered this month/week
   - **Active Users:** Number of graduates who logged in within the last 30 days
   - **Total Help Requests:** Total help requests sent (all-time and monthly breakdown)
   - **Help Request Status:** Breakdown of pending/accepted/rejected requests
   - **Most Searched Expertise Areas:** Top 10 most searched fields/expertise keywords
   - **Profile Completion Rate:** Percentage of graduates with complete vs. incomplete profiles
   - **Contact Methods Used:** Distribution of WhatsApp vs. email connections
   - **Graduate Growth Chart:** Line graph showing registration trends over past 12 months
4. System displays all statistics with visual elements (charts, graphs, percentages)
5. Admin reviews the statistics
6. Admin can optionally export the statistics report

### Alternative Flows
- **6a. Admin wants to filter by date range:**
  - Admin selects custom date range (e.g., "Last 3 months", "This year", or custom dates)
  - System recalculates and displays statistics for selected period
- **6b. Admin wants to export statistics:**
  - Admin clicks "Export Report"
  - System displays export options: PDF or Excel
  - Admin selects format
  - System generates downloadable report with all current statistics
  - System prompts download: "Statistics_Report_[Date].pdf" or ".xlsx"
- **6c. Admin clicks on specific metric for details:**
  - Example: Admin clicks on "Help Request Status"
  - System displays detailed breakdown: accepted (X%), rejected (Y%), pending (Z%)
  - Admin can drill down further to see individual requests
- **3a. No data available for certain metrics:**
  - System displays "N/A" or "No data available yet" for that metric
  - Example: If no events created, "Event Statistics" shows "0 events created"

### Postconditions
- Admin has viewed current system statistics
- Statistics remain on dashboard for continuous monitoring
- If exported, admin has downloadable report file