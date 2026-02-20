# System Actors

- **Graduate (New User)** – Registers and creates an account.
- **Graduate (Logged-in User)** – Searches, manages profile, sends and responds to help requests.
- **Admin** – Manages graduate profiles and monitors system statistics.

---

# Use-Case UML

*(Insert Use-Case UML Diagram Image Here)*

---

# Use Case Templates

---

## Global Use Case: Alumni Networking & Support System

**Name:** Alumni Networking & Support System  

**Brief Description:**  
A centralized system that enables graduates to register, manage their profiles, search for other graduates, send and respond to help requests, and allows administrators to monitor system statistics and activity.

**Actors:** Graduate, Admin  

**Preconditions:**
- System is operational
- Centralized Alumni Data database is available

**Basic Flow:**
1. User registers or logs into the system
2. User accesses system features (search, profile management, help requests)
3. System retrieves and updates data accordingly
4. Admin monitors system activity through statistics dashboard

**Exception Flows:**
- Invalid login credentials
- Duplicate email during registration
- Database connection failure

**Postconditions:**
- System data is updated
- Users successfully interact with system features

---

# User Use Cases

---

## Use Case 1: Search for Graduate

**Actors:** Graduate (logged in)

**Preconditions:**
- Graduate is logged in
- Approved graduate profiles exist in the database

**Basic Flow:**
1. Graduate navigates to the "Search for Graduate" page
2. System displays search interface with keyword and filter options
3. Graduate enters search keywords
4. Graduate clicks "Search"
5. System queries the database
6. System retrieves matching graduate profiles
7. System displays up to 20 results per page
8. Graduate selects a profile
9. System displays full profile details
10. Graduate contacts via WhatsApp or Email

**Exception Flows:**
- No results found → Display message to try different keywords
- More than 20 results → Display pagination controls

**Postconditions:**
- Search results displayed
- Graduate can contact selected graduate

---

## Use Case 2: Manage Graduate Profile

**Actors:** Graduate / Admin

**Preconditions:**
- User is logged in
- Graduate profile exists

**Basic Flow:**
1. User navigates to "Manage Graduate Profile"
2. System retrieves current profile data
3. System displays editable form
4. User updates information
5. User clicks "Save Changes"
6. System validates input
7. System updates database
8. System displays confirmation message

**Exception Flows:**
- Duplicate email → Display error message
- Required field empty → Display validation error
- User clicks Cancel → Discard changes

**Postconditions:**
- Profile updated in database
- Updated data reflected in search results

---

## Use Case 3: Sign Up as Graduate

**Actors:** Graduate (new user)

**Preconditions:**
- User is not already registered

**Basic Flow:**
1. User navigates to web application
2. User clicks "Sign up as Graduate"
3. System displays signup form
4. User fills required and optional fields
5. User submits form
6. System validates input
7. System creates new account (active status)
8. Password encrypted using bcrypt
9. Profile data stored in database
10. Welcome email sent
11. User automatically logged in
12. User redirected to dashboard
13. Success message displayed

**Exception Flows:**
- Email already exists → Error displayed
- Missing required fields → Highlight missing fields
- Weak password → Display password requirement error

**Postconditions:**
- New graduate account created
- Graduate logged in
- Profile searchable by other users

---

## Use Case 4: View and Respond to Graduate Help Request

**Actors:** Graduate (receiving request)

**Preconditions:**
- Graduate is logged in
- Help request exists

**Basic Flow:**
1. Graduate logs in
2. System shows pending requests notification
3. Graduate views requests
4. System displays request details
5. Graduate clicks Accept or Reject

**If Accept:**
- Status updated to "accepted"
- Contact information shared
- Email notification sent

**If Reject:**
- Status updated to "rejected"
- Contact information remains private
- Notification sent without contact details

**Postconditions:**
- Request stored with updated status
- System history updated

---

## Use Case 5: View System Statistics

**Actors:** Admin

**Preconditions:**
- Admin is logged in
- System contains activity data

**Basic Flow:**
1. Admin navigates to statistics dashboard
2. System retrieves current system data
3. System displays:
   - Total Graduates
   - New Registrations
   - Active Users
   - Total Help Requests
   - Help Request Status breakdown
   - Most Searched Expertise Areas
   - Profile Completion Rate
   - Contact Methods Used
   - Graduate Growth Chart
4. Admin reviews statistics
5. Admin may export report (PDF / Excel)

**Exception Flows:**
- No data available → Display "N/A"
- Admin selects custom date range → System recalculates data

**Postconditions:**
- Statistics displayed
- Optional report generated for download