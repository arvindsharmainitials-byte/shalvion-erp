# SHALVION Enterprise Suite

Integrated Business Management Platform — Next.js 14 + TypeScript + Tailwind CSS

## Modules Included
- **Dashboard** — Overview, KPIs, alerts, revenue chart, quick actions
- **Finance** — Invoices (GST auto-calc), Purchase Orders, Payroll + Salary Slips, Expenses
- **HR** — Employee Directory, Attendance (calendar view), Leave Management, Recruitment
- **Sales & CRM** — Pipeline (Kanban), Lead tracking, Contacts, Quotations
- **Operations** — Material Inventory, MRN (Material Receipt Notes), Movement Tracker, Projects, Assets
- **Analytics** — Revenue vs Expenses charts, top clients, budget utilisation
- **Admin** — User Access Management, Role Permission Matrix, Settings

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Run development server
npm run dev
# Open http://localhost:3000

# 3. Build for production
npm run build
npm start
```

## Deploy on Vercel (Free)
1. Push to GitHub
2. Go to https://vercel.com → New Project → Import your repo
3. Click Deploy — done!

## Deploy on Netlify
1. `npm run build`
2. Upload `.next` folder to Netlify

## Tech Stack
- **Next.js 14** — App Router
- **TypeScript** — Type safety
- **Tailwind CSS** — Styling
- **Recharts** — Charts & analytics
- **Lucide React** — Icons

## Project Structure
```
shalvion/
├── app/
│   ├── globals.css       # Global styles + utility classes
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Main app with navigation
├── components/
│   ├── Sidebar.tsx       # Navigation sidebar
│   ├── ui/               # Reusable UI components
│   │   ├── Badge.tsx
│   │   ├── StatCard.tsx
│   │   └── Avatar.tsx
│   └── modules/          # Feature modules
│       ├── Dashboard.tsx
│       ├── Invoices.tsx
│       ├── Employees.tsx
│       ├── Attendance.tsx
│       ├── CRM.tsx
│       ├── Inventory.tsx
│       ├── MRN.tsx
│       ├── Projects.tsx
│       ├── Payroll.tsx
│       ├── Analytics.tsx
│       ├── Users.tsx
│       └── Settings.tsx
└── lib/
    └── data.ts           # Mock data + helpers
```

## Adding Real Backend
Replace `lib/data.ts` with API calls:
```ts
// Example: fetch invoices from your API
const res = await fetch('/api/invoices')
const invoices = await res.json()
```

Recommended backends: **Supabase** (PostgreSQL + Auth), **Firebase**, or any REST/GraphQL API.
