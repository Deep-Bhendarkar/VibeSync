# 📄 IMPLEMENTATION_PLAN.md --- **VibeSync Implementation Plan**

------------------------------------------------------------------------

# 1. 🧠 Overview

-   **Project Name:** VibeSync\
-   **MVP Timeline:** ASAP (Target: 4 weeks)\
-   **Build Philosophy:**
    -   Build **functionality first, polish later**\
    -   Every step must produce a **testable output**\
    -   Avoid over-engineering; prioritize **working system + clean UX**

------------------------------------------------------------------------

# 📅 Milestones

  Milestone             Target   Deliverables
  --------------------- -------- -----------------------------
  Setup Complete        Day 3    Repo, DB, env configured
  Auth Ready            Day 7    Login + Google auth
  Core Features Ready   Day 18   Playlist generation working
  UI + Integration      Day 25   Full flow working
  Deployment            Day 28   Live MVP

------------------------------------------------------------------------

# ⚠️ Risk Mitigation

  Risk                 Impact   Mitigation
  -------------------- -------- ----------------------
  YouTube API limits   High     Cache results
  Slow animations      Medium   Optimize assets
  Auth bugs            High     Use tested libraries
  API failures         Medium   Add fallbacks

------------------------------------------------------------------------

# 2. 🟢 Phase 1: Project Setup

------------------------------------------------------------------------

## Step 1.1 --- Initialize Project

### Duration: 1 day

### Goal: Create base project structure

### Tasks

``` bash
# Create project
npx create-next-app@14.1.0 vibesync

cd vibesync

# Install dependencies
npm install axios zustand react-hook-form

# Backend setup
mkdir backend && cd backend
npm init -y
npm install express prisma pg jsonwebtoken bcrypt redis
```

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Frontend runs on localhost:3000\
-   [ ] Backend server runs on localhost:5000\
-   [ ] No dependency errors

Reference: TECH_STACK.md (Frontend + Backend)

------------------------------------------------------------------------

## Step 1.2 --- Environment Setup

### Duration: 0.5 day

### Goal: Configure all env variables

### Tasks

Create `.env.local`:

``` env
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Create `backend/.env`:

``` env
DATABASE_URL=
JWT_SECRET=
YOUTUBE_API_KEY=
WEATHER_API_KEY=
REDIS_URL=
```

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Env variables accessible in app\
-   [ ] No undefined variable errors

Reference: TECH_STACK.md (Environment Variables)

------------------------------------------------------------------------

## Step 1.3 --- Database Setup

### Duration: 1.5 days

### Goal: Setup DB schema

### Tasks

``` bash
npx prisma init
```

Add schema from BACKEND_STRUCTURE.md

``` bash
npx prisma migrate dev --name init
```

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] All tables created\
-   [ ] Relations working\
-   [ ] Prisma client generated

Reference: BACKEND_STRUCTURE.md (Schema)

------------------------------------------------------------------------

# 3. 🎨 Phase 2: Design System

------------------------------------------------------------------------

## Step 2.1 --- Design Tokens

### Duration: 1 day

### Goal: Setup Tailwind config

### Tasks

``` bash
npx tailwindcss init -p
```

Modify `tailwind.config.js` with tokens

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Colors match design system\
-   [ ] Typography applied globally

Reference: FRONTEND_GUIDELINES.md (Design Tokens)

------------------------------------------------------------------------

## Step 2.2 --- Core Components

### Duration: 2 days

### Goal: Build reusable UI components

### Tasks

1.  Build Button\
2.  Build Input\
3.  Build Card\
4.  Build Modal

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Components reusable\
-   [ ] All states working\
-   [ ] No styling inconsistencies

Reference: FRONTEND_GUIDELINES.md (Components)

------------------------------------------------------------------------

# 4. 🔐 Phase 3: Authentication

------------------------------------------------------------------------

## Step 3.1 --- Backend Auth

### Duration: 2 days

### Goal: Implement auth endpoints

### Tasks

1.  Create `/auth/register`\
2.  Create `/auth/login`\
3.  Implement JWT\
4.  Store refresh tokens

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] User can register\
-   [ ] Login returns tokens\
-   [ ] Protected routes work

Reference: BACKEND_STRUCTURE.md (Auth Endpoints)

------------------------------------------------------------------------

## Step 3.2 --- Frontend Auth

### Duration: 2 days

### Goal: Build login UI

### Tasks

1.  Create login page\
2.  Add Google login\
3.  Handle token storage

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Login flow works\
-   [ ] Redirect to dashboard\
-   [ ] Logout works

Reference: APP_FLOW.md (Onboarding Flow)

------------------------------------------------------------------------

# 5. 🎧 Phase 4: Core Features

------------------------------------------------------------------------

## Step 4.1 --- Mood-Based Playlist

### Duration: 3 days

### Goal: Generate playlist

### Tasks

1.  Backend playlist logic\
2.  API endpoint\
3.  Frontend input UI\
4.  Display results

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Playlist generated ≤3s\
-   [ ] ≥10 songs returned

Reference: PRD.md (Feature 1)

------------------------------------------------------------------------

## Step 4.2 --- YouTube Playback

### Duration: 1.5 days

### Tasks

1.  Integrate iframe player\
2.  Add controls

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Songs play correctly\
-   [ ] Controls work

Reference: PRD.md (Playback Feature)

------------------------------------------------------------------------

## Step 4.3 --- Playlist Ranking

### Duration: 2 days

### Tasks

1.  Implement scoring logic\
2.  Sort songs

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] Relevant songs first\
-   [ ] No duplicates

Reference: PRD.md

------------------------------------------------------------------------

# 6. 🧪 Phase 5: Testing

------------------------------------------------------------------------

## Unit Tests

### Goal

-   80% coverage

### Modules:

-   Auth
-   Playlist logic

------------------------------------------------------------------------

## E2E Tests

### Flows:

1.  Login → Generate playlist\
2.  Mood input → Playback

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] All tests pass\
-   [ ] No critical bugs

Reference: APP_FLOW.md

------------------------------------------------------------------------

# 7. 🚀 Phase 6: Deployment

------------------------------------------------------------------------

## Step 6.1 --- Staging

``` bash
vercel deploy
```

------------------------------------------------------------------------

## Step 6.2 --- Production

``` bash
vercel --prod
```

------------------------------------------------------------------------

## Step 6.3 --- Monitoring

-   Logs
-   Error tracking

------------------------------------------------------------------------

### Success Criteria ✅

-   [ ] App live\
-   [ ] No crashes\
-   [ ] Performance acceptable

------------------------------------------------------------------------

# ✅ MVP Success Checklist

-   [ ] User login works\
-   [ ] Playlist generation works\
-   [ ] Songs play correctly\
-   [ ] UI responsive\
-   [ ] No critical bugs

------------------------------------------------------------------------

# 🧠 FINAL NOTE

This plan ensures: - Fast execution\
- Clear milestones\
- Real working MVP
