## System Actors

- Graduate (New User)
- Graduate (Logged-in User)
- Admin


## Use-Case UML

![alt](
<img width="1012" height="481" alt="Screenshot 2026-02-17 214022" src="https://github.com/user-attachments/assets/b1f27183-8b55-4bad-b733-fe0b67d596bb" />
url)

### Short Explanation

The Use Case Diagram illustrates the main interactions between the two system actors: **Graduate** and **Admin**.

The **Graduate** can register, log in, complete the onboarding form, manage their profile, search for other graduates, and view or respond to help requests.

The **Admin** is responsible for managing graduate profiles, importing data, editing signup forms, approving registrations, managing events, and viewing system statistics.

Some use cases include internal processes such as **Validate Credentials** during login and **Send Notifications** during event management.

The diagram represents the functional scope of the Alumni Networking & Support System and defines clear role-based access to system features.
## System Actors

- Graduate (New User)
- Graduate (Logged-in User)
- Admin


## Use-Case UML

*(Insert Use-Case UML Diagram here)*


# Use-Case Templates


## Global Use Case: Alumni Networking & Support System

**Name:** Alumni Networking & Support System  

**Brief Description:**  
A centralized system that allows graduates to register, manage profiles, search for other graduates, send help requests, and enables administrators to monitor system statistics.

**Actors:** Graduate, Admin  

**Preconditions:**
- System is operational
- Centralized Alumni Data database is available

**Basic Flow:**
1. User signs up or logs in
2. User accesses system features
3. System processes user actions
4. System stores and retrieves data accordingly

**Exception Flows:**
- Invalid login credentials
- Duplicate email during registration
- Missing required fields
- Database unavailable

**Postconditions:**
- User action completed successfully
- System data updated accordingly


## User Use Cases:


# Use Case 1: Search for Graduate

**Use Case Name:** Search for Graduate  
**Actor(s):** Graduate (logged in)  
**Description:** A logged-in graduate searches for other graduates by field, expertise, or help needed.

## Preconditions
- Graduate is logged in to the system
- There are approved graduate profiles in the Centralized Alumni Data database

## Basic Flow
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

## Alternative Flows
- 6a. No results found:
  - System displays message: "No graduates found matching your search. Try different keywords."

- 6b. More than 20 results:
  - System displays first 20 results with pagination controls
  - Graduate can click "Next" to view more results

## Postconditions
- Search results are displayed to the graduate
- Graduate can contact other graduates directly via displayed contact information


# Use Case 2: Manage Graduate Profile

**Use Case Name:** Manage Graduate Profile  
**Actor(s):** Graduate (logged in) OR Admin  
**Description:** A graduate edits their own profile information, or an admin edits any graduate's profile.

## Preconditions
- Graduate is logged in to the system (for self-editing) OR Admin is logged in (for editing any profile)
- Graduate has completed the initial onboarding form

## Basic Flow (Graduate editing own profile)
1. Graduate navigates to "Manage Graduate Profile" page
2. System retrieves the graduate's current profile data from Centralized Alumni Data
3. System displays the profile in editable form with all fields (name, email, phone, field, expertise, areas of interest, bio, etc.)
4. Graduate updates desired fields (e.g., adds new expertise area, updates phone number, changes availability status)
5. Graduate clicks "Save Changes"
6. System validates the updated information
7. System updates the profile in Centralized Alumni Data
8. System sends notification confirming the changes
9. System displays success message: "Profile updated successfully."

## Alternative Flows
- 6a. Email address is changed to one that already exists:
  - System displays error: "This email is already in use by another graduate."
  - Graduate must use a different email or keep the current one

- 6b. Required field is cleared:
  - System displays error: "This field is required and cannot be empty."
  - Graduate re-enters information

- 1a. Admin editing a graduate's profile:
  - Admin navigates to graduate management section
  - Admin searches for and selects a specific graduate
  - System displays that graduate's profile in editable form
  - Admin makes changes and clicks "Save"
  - System updates the profile in Centralized Alumni Data
  - System sends email to the graduate notifying them of the profile changes made by admin

- 4a. Graduate wants to cancel changes:
  - Graduate clicks "Cancel"
  - System discards unsaved changes
  - System returns to profile view with original data

## Postconditions
- Graduate's profile is updated in Centralized Alumni Data
- Updated information is immediately reflected in search results
- If areas of interest changed, future event notifications will match the new interests


# Use Case 3: Sign Up as Graduate

**Use Case Name:** Sign Up as Graduate  
**Actor(s):** Graduate (new user)  
**Description:** A new graduate registers for an account and gains immediate access to the system.

## Preconditions
- The graduate is not already registered in the system
- The signup form has been configured by an admin with required and optional fields

## Basic Flow
1. Graduate navigates to the web application
2. Graduate clicks "Sign up as Graduate"
3. System displays the signup form with admin-configured fields
4. Graduate fills in all required fields and any desired optional fields
5. Graduate submits the form
6. System validates the input
7. System creates a new graduate account with "active" status
8. System encrypts and stores the password using bcrypt
9. System stores all profile data in the Centralized Alumni Data database
10. System sends a welcome email
11. System automatically logs the graduate in
12. System redirects graduate to dashboard
13. System displays success message

## Alternative Flows
- Email already exists
- Required fields missing
- Weak password

## Postconditions
- New graduate account created
- Graduate logged in
- Profile searchable


# Use Case 4: View Graduate Request

**Use Case Name:** View and Respond to Graduate Help Request  
**Actor(s):** Graduate  

## Preconditions
- Graduate is logged in
- Help request exists

## Basic Flow
1. Graduate logs in
2. System displays pending requests
3. Graduate views request details
4. Graduate clicks Accept or Reject
5. System updates request status
6. System sends notification

## Postconditions
- Request stored with updated status


# Use Case 5: View System Statistics

**Use Case Name:** View System Statistics  
**Actor(s):** Admin  

## Preconditions
- Admin is logged in
- System contains data

## Basic Flow
1. Admin navigates to statistics page
2. System retrieves current data
3. System displays statistics dashboard
4. Admin reviews statistics
5. Admin may export report

## Postconditions
- Statistics displayed
- Optional report generated

# Use-Case Templates


## Global Use Case: Alumni Networking & Support System

**Name:** Alumni Networking & Support System  

**Brief Description:**  
A centralized system that allows graduates to register, manage profiles, search for other graduates, send help requests, and enables administrators to monitor system statistics.

**Actors:** Graduate, Admin  

**Preconditions:**
- System is operational
- Centralized Alumni Data database is available

**Basic Flow:**
1. User signs up or logs in
2. User accesses system features
3. System processes user actions
4. System stores and retrieves data accordingly

**Exception Flows:**
- Invalid login credentials
- Duplicate email during registration
- Missing required fields
- Database unavailable

**Postconditions:**
- User action completed successfully
- System data updated accordingly


## User Use Cases:


# Use Case 1: Search for Graduate

**Use Case Name:** Search for Graduate  
**Actor(s):** Graduate (logged in)  
**Description:** A logged-in graduate searches for other graduates by field, expertise, or help needed.

## Preconditions
- Graduate is logged in to the system
- There are approved graduate profiles in the Centralized Alumni Data database

## Basic Flow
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

## Alternative Flows
- 6a. No results found:
  - System displays message: "No graduates found matching your search. Try different keywords."

- 6b. More than 20 results:
  - System displays first 20 results with pagination controls
  - Graduate can click "Next" to view more results

## Postconditions
- Search results are displayed to the graduate
- Graduate can contact other graduates directly via displayed contact information


# Use Case 2: Manage Graduate Profile

**Use Case Name:** Manage Graduate Profile  
**Actor(s):** Graduate (logged in) OR Admin  
**Description:** A graduate edits their own profile information, or an admin edits any graduate's profile.

## Preconditions
- Graduate is logged in to the system (for self-editing) OR Admin is logged in (for editing any profile)
- Graduate has completed the initial onboarding form

## Basic Flow (Graduate editing own profile)
1. Graduate navigates to "Manage Graduate Profile" page
2. System retrieves the graduate's current profile data from Centralized Alumni Data
3. System displays the profile in editable form with all fields (name, email, phone, field, expertise, areas of interest, bio, etc.)
4. Graduate updates desired fields (e.g., adds new expertise area, updates phone number, changes availability status)
5. Graduate clicks "Save Changes"
6. System validates the updated information
7. System updates the profile in Centralized Alumni Data
8. System sends notification confirming the changes
9. System displays success message: "Profile updated successfully."

## Alternative Flows
- 6a. Email address is changed to one that already exists:
  - System displays error: "This email is already in use by another graduate."
  - Graduate must use a different email or keep the current one

- 6b. Required field is cleared:
  - System displays error: "This field is required and cannot be empty."
  - Graduate re-enters information

- 1a. Admin editing a graduate's profile:
  - Admin navigates to graduate management section
  - Admin searches for and selects a specific graduate
  - System displays that graduate's profile in editable form
  - Admin makes changes and clicks "Save"
  - System updates the profile in Centralized Alumni Data
  - System sends email to the graduate notifying them of the profile changes made by admin

- 4a. Graduate wants to cancel changes:
  - Graduate clicks "Cancel"
  - System discards unsaved changes
  - System returns to profile view with original data

## Postconditions
- Graduate's profile is updated in Centralized Alumni Data
- Updated information is immediately reflected in search results
- If areas of interest changed, future event notifications will match the new interests


# Use Case 3: Sign Up as Graduate

**Use Case Name:** Sign Up as Graduate  
**Actor(s):** Graduate (new user)  
**Description:** A new graduate registers for an account and gains immediate access to the system.

## Preconditions
- The graduate is not already registered in the system
- The signup form has been configured by an admin with required and optional fields

## Basic Flow
1. Graduate navigates to the web application
2. Graduate clicks "Sign up as Graduate"
3. System displays the signup form with admin-configured fields
4. Graduate fills in all required fields and any desired optional fields
5. Graduate submits the form
6. System validates the input
7. System creates a new graduate account with "active" status
8. System encrypts and stores the password using bcrypt
9. System stores all profile data in the Centralized Alumni Data database
10. System sends a welcome email
11. System automatically logs the graduate in
12. System redirects graduate to dashboard
13. System displays success message

## Alternative Flows
- Email already exists
- Required fields missing
- Weak password

## Postconditions
- New graduate account created
- Graduate logged in
- Profile searchable


# Use Case 4: View Graduate Request

**Use Case Name:** View and Respond to Graduate Help Request  
**Actor(s):** Graduate  

## Preconditions
- Graduate is logged in
- Help request exists

## Basic Flow
1. Graduate logs in
2. System displays pending requests
3. Graduate views request details
4. Graduate clicks Accept or Reject
5. System updates request status
6. System sends notification

## Postconditions
- Request stored with updated status


# Use Case 5: View System Statistics

**Use Case Name:** View System Statistics  
**Actor(s):** Admin  

## Preconditions
- Admin is logged in
- System contains data

## Basic Flow
1. Admin navigates to statistics page
2. System retrieves current data
3. System displays statistics dashboard
4. Admin reviews statistics
5. Admin may export report

## Postconditions
- Statistics displayed
- Optional report generated