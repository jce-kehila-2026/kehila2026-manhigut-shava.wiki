# Test Plan 1 — Send Help Request

## 1. Scope

This test plan verifies the **Send Help Request** feature in the Young Women’s Network System. The feature allows graduates to request help from other community members.

### Out of Scope
- Login and authentication
- Admin moderation actions

---

## 2. Test Strategy

| Testing Type | Method |
|---|---|
| Functional Testing | Black-box |
| Integration Testing | Black-box + White-box |
| Regression Testing | Automated where possible |

Testing will occur after completion of the help-request module and before deployment.

---

## 3. Environment

- Browsers: Chrome, Safari, Firefox
- Operating Systems: Windows, macOS
- Database: Alumni database
- Internet connection required

---

## 4. Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Incorrect contact information | Validate profile fields before saving |
| Missing notifications | Test notification service thoroughly |
| Invalid requests | Add form validation |

---

## 5. Test Cases

### TC-001 — Valid Help Request Submission

| Field | Details |
|---|---|
| Test ID | TC-001 |
| Test Description | Verify graduate can send a valid help request |
| Pre-Condition | User is logged in |
| Test Steps | 1. Open help request form<br>2. Enter request details<br>3. Submit |
| Test Data | "Need internship recommendations" |
| Expected Results | Request is saved and notification is sent |

---

### TC-002 — Empty Request Submission

| Field | Details |
|---|---|
| Test ID | TC-002 |
| Test Description | Verify empty request cannot be submitted |
| Pre-Condition | User is on help request page |
| Test Steps | 1. Leave form empty<br>2. Click submit |
| Test Data | Empty text |
| Expected Results | Error message displayed |

---

### TC-003 — Contact Information Visibility

| Field | Details |
|---|---|
| Test ID | TC-003 |
| Test Description | Verify contact information is visible to community members |
| Pre-Condition | User account exists |
| Test Steps | 1. Open another graduate's profile |
| Test Data | Valid graduate profile |
| Expected Results | Contact information is displayed correctly |

---

## 6. Pass/Fail Criteria

- All help request submissions must work correctly
- Notifications must be delivered successfully
- Contact information must display correctly

---

## 7. Regression Testing

All help-request tests will be rerun whenever changes are made to notifications or profile data.

---

# Test Plan 2 — Manage Graduate Profile

## 1. Scope

This plan tests the **Graduate Profile Management** feature, including editing profile information.

### Out of Scope
- Registration
- Admin profile editing

---

## 2. Test Strategy

| Testing Type | Method |
|---|---|
| Functional Testing | Black-box |
| Unit Testing | White-box |
| Regression Testing | Automated |

---

## 3. Environment

- Web browser
- Connected database
- Stable internet connection

---

## 4. Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Incorrect profile data | Input validation |
| Data not saved | Database verification |
| Invalid contact details | Validation checks |

---

## 5. Test Cases

### TC-004 — Successful Profile Update

| Field | Details |
|---|---|
| Test ID | TC-004 |
| Test Description | Verify user can update profile information |
| Pre-Condition | User profile exists |
| Test Steps | 1. Open profile<br>2. Edit occupation<br>3. Save |
| Test Data | "Software Engineering Student" |
| Expected Results | Profile updates successfully |

---

### TC-005 — Invalid Phone Number

| Field | Details |
|---|---|
| Test ID | TC-005 |
| Test Description | Verify invalid phone numbers are rejected |
| Pre-Condition | User on edit profile page |
| Test Steps | Enter invalid phone number and save |
| Test Data | "abc123" |
| Expected Results | Validation error appears |

---

### TC-006 — Save Campus Information

| Field | Details |
|---|---|
| Test ID | TC-006 |
| Test Description | Verify campus information is stored correctly |
| Pre-Condition | User editing profile |
| Test Steps | Select campus and save |
| Test Data | "Hebrew University" |
| Expected Results | Campus displayed correctly on profile |

---

## 6. Pass/Fail Criteria

- All profile updates must save correctly
- Invalid data must be rejected
- Updated information must display correctly

---

## 7. Regression Testing

Repeat tests after any changes to profile structure or database schema.

---

# Test Plan 3 — Post Content to Feed

## 1. Scope

This test plan verifies the **Posting System** where graduates can publish posts to the community feed.

### Out of Scope
- Messaging system
- Event management

---

## 2. Test Strategy

| Testing Type | Method |
|---|---|
| Functional Testing | Black-box |
| Integration Testing | Black-box |
| Regression Testing | Automated |

---

## 3. Environment

- Browser-based web application
- Active database connection
- Feed service enabled

---

## 4. Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Inappropriate content | Admin moderation testing |
| Post upload failure | Database/API validation |
| Broken feed ordering | Sorting tests |

---

## 5. Test Cases

### TC-007 — Create Valid Post

| Field | Details |
|---|---|
| Test ID | TC-007 |
| Test Description | Verify user can publish a valid post |
| Pre-Condition | User logged in |
| Test Steps | 1. Open feed<br>2. Write post<br>3. Publish |
| Test Data | "Looking for AI internship opportunities" |
| Expected Results | Post appears in feed |

---

### TC-008 — Empty Post Submission

| Field | Details |
|---|---|
| Test ID | TC-008 |
| Test Description | Verify empty posts cannot be published |
| Pre-Condition | User on feed page |
| Test Steps | Click publish without content |
| Test Data | Empty text |
| Expected Results | Error message shown |

---

### TC-009 — Feed Ordering

| Field | Details |
|---|---|
| Test ID | TC-009 |
| Test Description | Verify newest posts appear first |
| Pre-Condition | Multiple posts exist |
| Test Steps | Create new post |
| Test Data | Sample post |
| Expected Results | New post appears at top of feed |

---

## 6. Pass/Fail Criteria

- All posting functions must work correctly
- New posts must appear correctly in the feed
- Invalid posts must be rejected

---

## 7. Regression Testing

Rerun feed tests after updates to posting or notification systems.