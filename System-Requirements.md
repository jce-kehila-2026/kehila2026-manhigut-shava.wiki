## Functional Requirements

### User Authentication & Roles
The web application supports two distinct user roles, Graduate and Admin, each with secure password-protected login and access limited strictly to their own features through middleware authentication checks, ensuring no user can perform actions outside their role even if attempting direct URL access.

---

### Profile Creation & Management
Graduates complete a structured onboarding form upon signup, with fields configured by admins (default fields: first name, last name, phone, email, areas of interest). Admins have full control to create, edit, add, or remove form fields as organizational needs evolve. Graduates can edit their own profiles after initial submission. All profile data is stored in a centralized alumni database accessible for search and matching purposes.

---

### Help Discovery & Matching
Graduates can search for other graduates using keyword filters (field, expertise, or specific help needed) with search results displaying up to 20 profiles per page. Each profile card shows the graduate’s name, field, expertise areas, and direct contact options (clickable WhatsApp link and email address) so graduates can connect instantly without leaving the web platform.

---

### Admin Management & Insights
Admins can bulk-import member data from Excel files (.xlsx format, with validation for required fields), manually create or edit individual graduate profiles, review incoming graduate registration requests for approval, configure and modify the onboarding form structure and fields, and access a real-time statistics dashboard showing metrics including total graduates, new registrations per month, most-searched expertise areas, and event attendance rates.

---

### Event Management & Notifications
Admins create and post event reminders using a standardized form (event name, date, time, location, description, registration link, target interest areas, and optional responsible graduate assignment). The web application automatically sends notifications to graduates whose profile interests match the event’s target areas.

The notification includes basic event information (“New event: [Topic] on [Day/Date] - Want to register?”) with a clickable link to register in the other website.
