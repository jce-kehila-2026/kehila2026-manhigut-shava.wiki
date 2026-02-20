# Functional and Non-Functional Requirements

## Non-Functional Requirements

### Usability
The interface is designed so that any new graduate can complete the full signup and onboarding process independently, without guidance or training, within 20-30 minutes (accounting for detailed profile information entry), ensuring accessibility for all members regardless of technical background. The visual design uses a blue/royal blue color scheme consistent with the organization's existing incomplete website until further logo and branding updates are finalized.

### Performance
The web-based system handles up to 700 concurrent users with all pages loading within 2 seconds on standard broadband connections (minimum 10 Mbps) and search results returning within 1 second, ensuring efficient operation during high-traffic periods such as event announcements.

### Security & Privacy
All personal data is protected through bcrypt-encrypted passwords (minimum 8 characters with complexity requirements) and strict role-based access control that prevents graduates from accessing admin functions and vice versa. Admin logs automatically track all sensitive actions including data imports, permission grants, and profile edits with timestamps and user identifiers for audit purposes.

### Maintainability
The web application is built in clearly separated, documented components (authentication module, profile module, search module, event module, admin module) so that new features can be added and bugs fixed without breaking existing functionality. Each module includes inline code documentation and a README file, reducing future development time and minimizing risk when onboarding new developers.

---

## Functional Requirements

### User Authentication & Roles
The web application supports two distinct user roles, Graduate and Admin, each with secure password-protected login and access limited strictly to their own features through middleware authentication checks, ensuring no user can perform actions outside their role even if attempting direct URL access.

### Profile Creation & Management
Graduates complete a structured onboarding form upon signup, with fields configured by admins (default fields: first name, last name, phone, email, areas of interest). Admins have full control to create, edit, add, or remove form fields as organizational needs evolve. Graduates can edit their own profiles after initial submission. All profile data is stored in a centralized alumni database accessible for search and matching purposes.

### Help Discovery & Matching
Graduates can search for other graduates using keyword filters (field, expertise, or specific help needed) with search results displaying up to 20 profiles per page. Each profile card shows the graduate's name, field, expertise areas, and direct contact options (clickable WhatsApp link and email address) so graduates can connect instantly without leaving the web platform.

### Admin Management & Insights
Admins can bulk-import member data from Excel files (.xlsx format, with validation for required fields), manually create or edit individual graduate profiles, review incoming graduate registration requests for approval, configure and modify the onboarding form structure and fields, and access a real-time statistics dashboard showing metrics including total graduates, new registrations per month, most-searched expertise areas, and event attendance rates.

### Event Management & Notifications
Admins create and post event reminders using a standardized form (event name, date, time, location, description, registration link, target interest areas, and optional responsible graduate assignment). The web application automatically sends notifications to graduates whose profile interests match the event's target areas.

The notification includes basic event information ("New event: [Topic] on [Day/Date] - Want to register?") with a clickable link to register in the other website.