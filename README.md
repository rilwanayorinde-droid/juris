# JURIS Website v2 — Setup & Vercel Deployment Guide

## What's in this project

| File | What it does |
|---|---|
| `index.html` | Landing page |
| `intake.html` | 5-step smart intake form (the main user action) |
| `lawyers.html` | Searchable lawyer listings with filters |
| `book.html` | Appointment booking with calendar |
| `signup.html` | User / Lawyer account creation |
| `login.html` | Login page |
| `services.html` | Full services with pricing |
| `contact.html` | Contact form |
| `css/style.css` | Shared design system |
| `css/home.css` | Home page styles |
| `js/main.js` | Shared JS (nav, animations, toast) |

---

## STEP 1 — Set up in VS Code

Open PowerShell and run:
```powershell
mkdir "C:\Users\Dr Yusuf\Desktop\juris"
cd "C:\Users\Dr Yusuf\Desktop\juris"
code .
```

Then drag all files from this ZIP into VS Code's file explorer panel (left side), keeping the folder structure.

Right-click `index.html` → **Open with Live Server** to preview locally.

---

## STEP 2 — Push to GitHub

In the VS Code terminal:
```powershell
git init
git add .
git commit -m "JURIS website launch"
```

Then:
1. Go to **github.com** → click **New Repository**
2. Name it `juris` → Public → **Create repository**
3. Copy the commands GitHub shows you and paste them in the terminal

---

## STEP 3 — Deploy to Vercel (Free)

### Option A — Using the Vercel website (easiest)

1. Go to **vercel.com** and sign up (use your GitHub account)
2. Click **"Add New Project"**
3. Click **"Import"** next to your `juris` GitHub repo
4. Leave all settings as default — click **Deploy**
5. Your site goes live at `https://juris.vercel.app` in about 30 seconds

### Option B — Using Vercel CLI (from terminal)

Install Vercel CLI:
```powershell
npm install -g vercel
```

Deploy:
```powershell
cd "C:\Users\Dr Yusuf\Desktop\juris"
vercel
```

Follow the prompts — it asks you to log in, then deploys automatically.

### Custom Domain (when you're ready)
1. Buy a domain (e.g. `juris.ng`) from any registrar
2. In Vercel dashboard → your project → **Settings → Domains**
3. Add your domain — Vercel gives you DNS settings to copy to your registrar
4. Done — live in under an hour

---

## STEP 4 — Every time you update the site

Edit files in VS Code, then:
```powershell
git add .
git commit -m "Updated lawyer listings"
git push
```

Vercel auto-deploys every push. Your live site updates in ~20 seconds.

---

## Site Pages & What Users Can Do

| Page | Actions available |
|---|---|
| Home | Navigate, CTA clicks, scroll animations |
| intake.html | 5-step form — select category, describe issue, set urgency, enter contact, see match summary |
| lawyers.html | Search by name, filter by speciality / location / availability / rating, message a lawyer, book |
| book.html | Pick date on calendar, pick time slot, select meeting type, confirm booking |
| signup.html | Choose user or lawyer account, fill form, submit |
| login.html | Log in form |
| services.html | Browse all services by category with pricing |
| contact.html | Send a message |

---

## Next Phase — Making it a Real App

When ready to add a real backend:
1. **Supabase** (free) — database, authentication, real user accounts
2. **Paystack** — Nigerian payment gateway (add to booking page)
3. **Twilio** — SMS notifications for bookings and matches
4. **Next.js** — convert to a proper React app for the dashboard

Built by Yusuf Ayorinde Rilwan for JURIS Technologies Ltd.
