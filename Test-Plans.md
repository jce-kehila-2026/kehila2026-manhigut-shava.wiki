# Young Women’s Network System — Test Plan
---

# 1. Scope

This test plan verifies the main features of the Young Women’s Network System, including:

- Sending help requests
- Managing graduate profiles
- Publishing posts to the community feed
- Notifications and feed updates
- Contact information visibility

### Out of Scope
- Login and authentication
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
- Database: Alumni database
- Stable internet connection required

---

# 5. Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Invalid profile information | Input validation |
| Missing notifications | Notification service testing |
| Empty or invalid posts | Form validation |
| Broken feed ordering | Sorting and timestamp tests |
| Data not saved correctly | Database verification |
| Incorrect contact information | Validation checks |

---

# 6. Test Cases

| Test ID | Test Description | Pre-Condition | Test Steps | Test Data | Expected Results | Actual Results | Pass/Fail |
|---|---|---|---|---|---|---|---|
| TC-001 | Verify graduate can submit a valid help request | User is logged in | 1. Open help request form<br>2. Enter request details<br>3. Submit | "Need internship recommendations" | Request is saved and notification is sent | — | — |
| TC-002 | Verify empty help request cannot be submitted | User is on help request page | 1. Leave request field empty<br>2. Click submit | Empty text | Validation error message appears | — | — |
| TC-003 | Verify users can view contact information of other graduates | Graduate profiles exist | Open another graduate’s profile | Valid graduate profile | Contact information is displayed correctly | — | — |
| TC-004 | Verify user can update profile information | User profile exists | 1. Open profile page<br>2. Edit occupation<br>3. Save | "Software Engineering Student" | Profile updates successfully | — | — |
| TC-005 | Verify invalid phone numbers are rejected | User is on profile edit page | Enter invalid phone number and save | "abc123" | Validation error appears | — | — |
| TC-006 | Verify campus information is stored correctly | User editing profile | Select campus and save | "Hebrew University" | Campus appears correctly on profile | — | — |
| TC-007 | Verify user can publish a valid post | User logged in | 1. Open feed<br>2. Write post<br>3. Publish | "Looking for AI internship opportunities" | Post appears in feed | — | — |
| TC-008 | Verify empty posts cannot be published | User is on feed page | Click publish without entering content | Empty text | Validation error message appears | — | — |
| TC-009 | Verify newest posts appear first in the feed | Multiple posts exist | Create a new post | Sample post | New post appears at the top of the feed | — | — |
| TC-010 | Verify notifications are sent after help request creation | Notifications enabled | Submit a help request | Help request text | Notification appears for relevant users | — | — |

---

# 7. Pass/Fail Criteria

- All critical features must function correctly
- No major validation failures allowed
- Notifications and feed updates must work correctly
- Invalid data must be rejected

---

# 8. Regression Testing

All tests will be rerun whenever major changes are made to:
- Feed system
- Notification service
- Profile structure
- Database schema

