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
- **6a. No results found:**
  - System displays message: "No graduates found matching your search. Try different keywords."

- **6b. More than 20 results:**
  - System displays first 20 results with pagination controls
  - Graduate can click "Next" to view more results

## Postconditions
- Search results are displayed to the graduate
- Graduate can contact other graduates directly via displayed contact information


---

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

## Postconditions
- Graduate's profile is updated in Centralized Alumni Data
- Updated information is immediately reflected in search results
- If areas of interest changed, future event notifications will match the new interests