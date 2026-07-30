# BogrotNet — רשת בוגרות מנהיגות שווה

> פלטפורמת הרשת החברתית הפרטית לבוגרות תוכנית מנהיגות שווה (YWP)  
> A private social network for alumnae of the Young Women's Program (YWP)

**Live site:** https://bogrotnet.web.app

---

## Quick Navigation

| Page | What's inside |
|------|--------------|
| [[Home]] | This page — project overview and links |
| [[User-Guide]] | Step-by-step guide for members and admins |
| [[Architecture-and-Design]] | System architecture and technical design |
| [[Requirements]] | Project requirements |
| [[Use-Case-Templates]] | Use cases |
| [[Test-Plans]] | Testing documentation |
| [[Privacy-and-Data-Protection]] | Privacy policy and data handling |
| [[Risk-Assessment]] | Risk analysis |

---

## What is BogrotNet?

BogrotNet is a secure, invite-only social network built for the graduates ("bogrot") of the Young Women's Program run by the Equal Leadership Movement (מנהיגות שווה). It replaces scattered Excel files and WhatsApp groups with one platform where graduates can:

- Connect with each other and stay in touch after the program
- Post to a shared community feed
- Chat directly with other graduates
- Ask for and offer help through the community help feed
- Find mentors or become one
- Discover job opportunities and events posted by the organization

Admins (YWP staff) can manage the community, moderate content, import/export data, and view analytics — all from a built-in admin panel.

---

## Team

| Name | Role |
|------|------|
| Joelle Zanbil | Team Lead |
| Shahd Karawi | Developer |
| Salman Nairoukh | Developer |

**NGO Contact:** Nitzan Senior Schneior — anitzan86@gmail.com

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + Vite 8 |
| Database | Firebase Firestore |
| Auth | Firebase Authentication (Email OTP + Google) |
| Storage | Firebase Storage |
| Hosting | Firebase Hosting — bogrotnet.web.app |
| Email | SendGrid via Firebase Cloud Functions |

---

## For Developers — Getting Started

See the [README](https://github.com/jce-kehila-2026/kehila2026-manhigut-shava#readme) for full installation instructions, environment setup, deployment steps, and security/key management guide.

```bash
git clone https://github.com/jce-kehila-2026/kehila2026-manhigut-shava.git
cd kehila2026-manhigut-shava/frontend
cp .env.example .env   # fill in Firebase credentials
npm install
npm run dev
```
