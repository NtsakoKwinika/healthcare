# Dr TM Mphahlele Medical Services — Website

> **Holistic Health Care Solutions** — a professional healthcare website with appointment booking functionality for Dr Tsholo Mphahlele's medical practice.

---

## 🌐 Live Site

Once deployed to GitHub Pages, your site will be available at:

```
https://<your-username>.github.io/<your-repo-name>/
```

---

## 📋 Features

- **Hero Section** — Practice overview, doctor credentials, and quick stats
- **Services** — Full list of 10+ services with animated cards
- **Fees** — Transparent pricing for Online Consultations, House Visits & Chronic Care
- **Practice Hours** — Weekday, Saturday, and Sunday / Public Holiday hours
- **Virtual Consultations** — Zoom, Teams, WhatsApp, Phone Call options
- **Appointment Booking System** — Interactive calendar with:
  - Date picker (disabled past dates & non-practice days)
  - Time slot selection based on practice hours
  - Booked-slot awareness (slots marked unavailable once taken)
  - Form validation with user-friendly error/success messages
- **Contact Info** — Email, phone, and WhatsApp direct links
- **Responsive Design** — Works on mobile, tablet, and desktop
- **Scroll Animations** — Smooth reveal effects on scroll

---

## 🚀 Deploy to GitHub Pages

### Option 1 — GitHub Web UI (easiest)

1. Create a new GitHub repository (e.g. `drmphahlele-medical`)
2. Click **"uploading an existing file"** on the repository page
3. Upload `index.html`
4. Go to **Settings → Pages**
5. Under **Source**, select `main` branch and `/ (root)` folder
6. Click **Save**
7. Your site will be live within a minute at the URL shown

### Option 2 — Git CLI

```bash
# 1. Clone or initialise your repo
git init
git remote add origin https://github.com/<username>/<repo>.git

# 2. Add the file
git add index.html README.md
git commit -m "Initial commit: Dr Mphahlele medical website"
git push -u origin main

# 3. Enable GitHub Pages
# Go to repo Settings → Pages → Source: main / root → Save
```

---

## 🗂 File Structure

```
/
├── index.html      # Complete single-file website (HTML + CSS + JS)
└── README.md       # This file
```

> The website is intentionally a **single HTML file** — no build tools, frameworks, or dependencies required. Everything is self-contained and deploys instantly to GitHub Pages.

---

## ✏️ Customisation Guide

All customisable content is clearly labelled in `index.html`:

| What to change | Where to find it |
|---|---|
| Doctor name / credentials | `<!-- HERO -->` section, `.doctor-name`, `.doctor-creds` |
| Contact email / phone | Footer and `<!-- BOOKING -->` section |
| Services list | `<!-- SERVICES -->` section |
| Consultation fees | `<!-- FEES -->` section + hero stats |
| Practice hours | `<!-- HOURS -->` section + `HOURS_BY_DAY` JS object |
| Pre-booked slots | `const BOOKED = { ... }` in `<script>` |
| Brand colours | `:root { --navy, --teal, --gold, ... }` CSS variables |

---

## 🔗 Booking Integration (Production)

The current booking form simulates availability locally in the browser. For a production system with real booking management, replace the form submit handler with one of:

- **Formspree** — `https://formspree.io` (free tier, sends form to email)
- **EmailJS** — sends booking confirmation emails directly from the browser
- **Google Sheets** — via Google Apps Script webhook
- **WhatsApp redirect** — pre-fill a WhatsApp message with booking details

### Example: Formspree Integration

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
  <!-- existing form fields -->
  <input type="hidden" name="date" id="hiddenDate" />
  <input type="hidden" name="time" id="hiddenTime" />
</form>
```

---

## 📱 Contact

| Channel | Details |
|---|---|
| 📧 Email | drtmphahlele@outlook.com |
| 📞 Phone / WhatsApp | 060 402 6590 |
| 🏥 Registration | MP 0995398 · PR No. 1330829 |

---

## 📄 License

Website design and code © 2025 Dr TM Mphahlele Medical Services (Pty) Ltd. All rights reserved.
