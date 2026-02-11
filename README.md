# GovCon Giants Planner

A standalone Action Planner for GovCon Giants' 2026 Government Contracting Action Plan. Users track progress across 5 phases and 36 tasks, earn badges, build streaks, and receive weekly digest emails.

## Tech Stack

- **Framework:** Next.js 16 + React 19 + TypeScript
- **Styling:** Tailwind CSS 4
- **Database:** Supabase (PostgreSQL + Auth)
- **Email:** Nodemailer (Gmail SMTP)
- **PDF Export:** jsPDF

## Getting Started

### 1. Clone & Install

```bash
git clone <repo-url>
cd govcon-planner
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env.local` and fill in the values:

```bash
cp .env.example .env.local
```

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_PLANNER_SUPABASE_URL` | Your Supabase project URL |
| `NEXT_PUBLIC_PLANNER_SUPABASE_ANON_KEY` | Supabase anon/public key |
| `PLANNER_SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key (server-side only, for weekly digest cron) |
| `PLANNER_ACCESS_CODE` | Access code required for new signups |
| `SMTP_USER` | Gmail address for sending emails |
| `SMTP_PASSWORD` | Gmail app password |
| `CRON_SECRET` | Secret for authenticating the weekly digest cron endpoint |

### 3. Set Up the Database

Run the SQL schema in your Supabase SQL editor:

```
src/lib/supabase/planner-schema.sql
```

This creates:
- `user_plans` table (task progress, notes, due dates, custom tasks)
- `planner_gamification` table (streaks, badges, onboarding status)
- Row Level Security policies
- Auto-updating `updated_at` triggers

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) - it redirects to `/planner`.

## Project Structure

```
src/
├── app/
│   ├── layout.tsx                     # Root layout (light theme)
│   ├── globals.css                    # Tailwind import
│   ├── page.tsx                       # Redirect / → /planner
│   ├── planner/
│   │   ├── layout.tsx                 # AuthProvider wrapper
│   │   ├── page.tsx                   # Dashboard (progress, phases, gamification)
│   │   ├── login/page.tsx             # Login / Signup with access code
│   │   ├── forgot-password/page.tsx   # Password reset request
│   │   ├── reset-password/page.tsx    # Set new password
│   │   ├── phase/[phaseId]/page.tsx   # Phase detail (tasks, drag-drop, bulk actions)
│   │   └── resources/page.tsx         # Videos, templates, tips
│   └── api/planner/
│       ├── verify-access-code/route.ts # Validates signup access code
│       └── weekly-digest/route.ts      # Cron: weekly progress email
├── components/planner/
│   ├── OnboardingFlow.tsx             # 3-screen welcome walkthrough
│   └── ConfettiCelebration.tsx        # Celebration animation
└── lib/
    ├── planner-email.ts               # Weekly digest email template
    ├── supabase/
    │   ├── planner-client.ts          # Supabase client (browser + admin)
    │   ├── AuthContext.tsx             # React auth context/provider
    │   ├── auth.ts                    # Sign in/up/out/reset functions
    │   ├── planner.ts                 # Task CRUD, seeding, progress
    │   ├── gamification.ts            # Streaks, badges, onboarding
    │   └── planner-schema.sql         # Database schema
    └── utils/
        └── exportPlan.ts              # PDF export (single phase + full plan)
```

## Features

### 5 Phases, 36 Tasks
1. **Setup** (12 tasks) - SAM.gov, UEI, NAICS, capability statement
2. **Bidding** (6 tasks) - Finding and responding to opportunities
3. **Business Development** (7 tasks) - Networking, industry events, supplier lists
4. **Business Enhancement** (7 tasks) - Certifications, mentor-protege, speaking
5. **Contract Management** (4 tasks) - PIEE/WAWF, compliance, communication

### Gamification
- Daily streaks with best-streak tracking
- 8 badges: First Step, Momentum Builder, Dedicated, Phase Champion, GovCon Giant, Three-Day Streak, Week Warrior, Unstoppable
- Confetti celebration on milestones

### Task Management
- Priority levels (High / Medium / Low)
- Due dates and notes
- Custom task creation
- Drag-and-drop reordering
- Bulk actions (mark all complete/incomplete, clear notes)
- PDF export per phase or full plan

### Weekly Digest Email
- Automated Monday 9am EST via Vercel Cron
- Shows progress %, tasks completed this week, streak, badges, next 3 tasks

## Deploying to Vercel

1. Push to GitHub
2. Import in Vercel
3. Set environment variables in Vercel dashboard
4. The `vercel.json` cron schedule is picked up automatically

## Supabase Auth Setup

In your Supabase dashboard:
1. Enable Email auth provider
2. Set the Site URL to your deployed URL
3. Add redirect URLs: `https://your-domain.com/planner/reset-password`
