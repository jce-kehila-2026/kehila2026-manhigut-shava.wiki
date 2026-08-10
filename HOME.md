# BogrotNet — רשת בוגרות מנהיגות שווה

> פלטפורמת הרשת החברתית הפרטית לבוגרות תוכנית מנהיגות שווה  
> A private social network for alumnae of the Young Women's Program (YWP)

**Live site:** https://bogrotnet.web.app

---

## About

BogrotNet is a secure, invite-only social platform built for the graduates ("bogrot") of **The Movement for Equal Leadership** (התנועה למנהיגות שווה) — an NGO promoting young women's public and political leadership in Israel.

The platform replaces scattered Excel files and WhatsApp groups with a single, private space where graduates can stay connected after the program ends. Every member has a verified profile, and all communication stays within the platform.

The system gives the organization full oversight of the community — from managing members and content to viewing analytics and handling reports — while giving graduates a safe, professional space that feels like a social network built for them.

---

## What It Does

**For Graduates (Members):**
- Build and maintain a personal profile with your expertise and interests
- Post to a shared community feed, share stories, like and comment
- Chat privately with other graduates
- Ask for help from the community or offer help to others
- Find or become a mentor
- Browse job listings and RSVP to events
- Get birthday wishes from your network

**For Admins (YWP Staff):**
- Manage all member accounts (create, edit, delete, import from Excel)
- Moderate posts and handle reports
- Block problematic email addresses
- View full activity logs and statistics
- Configure the homepage slideshow
- Assign granular admin permissions to staff members

---

## Wiki Pages

| Page | What's inside |
|------|--------------|
| [[Home]] | Project overview (this page) |
| [[Software-Documentation]] | **Summary doc for the organization** — installation, user instructions, FAQ, support |
| [[Member-Guide-EN]] / [[Member-Guide-HE]] | Full guide for members — feed, chat, help posts, profile |
| [[Admin-Guide-EN]] / [[Admin-Guide-HE]] | Full guide for admins — users, permissions, moderation |
| [[Architecture-and-Design]] | System architecture and technical design |
| [[Requirements]] | Project requirements |
| [[Use-Case-Templates]] | Use case documentation |
| [[Test-Plans]] | Testing documentation |
| [[Privacy-and-Data-Protection]] | Privacy policy and data handling |
| [[Risk-Assessment]] | Risk analysis |

---

## Team

| Name | Role |
|------|------|
| Joelle Zanbil | Team Lead & Developer |
| Shahd Karawi | Developer |
| Salman Nairoukh | Developer |

**NGO Contact:** Nitzan Senior Schneior — anitzan86@gmail.com / 058-627-7762

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + Vite 8 |
| Database | Cloud Firestore (Firebase) |
| Authentication | Firebase Auth — Email OTP + Google OAuth |
| File Storage | Firebase Storage |
| Hosting | Firebase Hosting — bogrotnet.web.app |
| Email (OTP) | SendGrid via Firebase Cloud Functions |

---

## For Developers

See the [README](https://github.com/jce-kehila-2026/kehila2026-manhigut-shava#readme) for full installation, environment setup, deployment, and handover documentation.
