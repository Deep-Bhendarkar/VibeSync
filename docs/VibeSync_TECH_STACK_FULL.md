# 📄 TECH_STACK.md --- **VibeSync Technology Stack Documentation**

------------------------------------------------------------------------

# 🧠 App Context

-   **Type:** Web Application (Full-stack)
-   **Scale:** MVP → Small Scale Production
-   **Timeline:** MVP in 4--6 weeks

------------------------------------------------------------------------

# 🎯 FRONTEND STACK

------------------------------------------------------------------------

## 1. Framework

-   **Name:** Next.js\
-   **Version:** 14.1.0\
-   **Docs:** https://nextjs.org/docs

### Reason

-   App Router enables scalable routing
-   Built-in SSR/SSG for performance
-   Easy deployment with Vercel

### Alternatives

-   React (Rejected: requires more setup)
-   Vue (Rejected: ecosystem mismatch with stack)

------------------------------------------------------------------------

## 2. Language

-   **Name:** TypeScript\
-   **Version:** 5.3.3\
-   **Docs:** https://www.typescriptlang.org/docs/

### Reason

-   Type safety
-   Better maintainability
-   Industry standard

### Alternatives

-   JavaScript (Rejected: no type safety)

------------------------------------------------------------------------

## 3. Styling

-   **Name:** Tailwind CSS\
-   **Version:** 3.4.1\
-   **Docs:** https://tailwindcss.com/docs

### Reason

-   Fast UI development
-   Utility-first approach
-   Highly customizable

### Alternatives

-   CSS Modules (Rejected: slower scaling)
-   Bootstrap (Rejected: less flexible UI)

------------------------------------------------------------------------

## 4. State Management

-   **Name:** Zustand\
-   **Version:** 4.4.1\
-   **Docs:** https://docs.pmnd.rs/zustand/getting-started/introduction

### Reason

-   Lightweight
-   No boilerplate
-   Perfect for MVP

### Alternatives

-   Redux (Rejected: too complex)
-   Context API (Rejected: scalability issues)

------------------------------------------------------------------------

## 5. Forms

-   **Name:** React Hook Form\
-   **Version:** 7.49.3\
-   **Docs:** https://react-hook-form.com

### Reason

-   High performance
-   Easy validation

### Alternatives

-   Formik (Rejected: slower, heavier)

------------------------------------------------------------------------

## 6. HTTP Client

-   **Name:** Axios\
-   **Version:** 1.6.7\
-   **Docs:** https://axios-http.com/docs/intro

### Reason

-   Simple API handling
-   Interceptors support

### Alternatives

-   Fetch API (Rejected: lacks interceptors)

------------------------------------------------------------------------

## 7. UI Components

-   **Name:** shadcn/ui\
-   **Version:** 0.8.0\
-   **Docs:** https://ui.shadcn.com

### Reason

-   Modern UI
-   Tailwind compatible

### Alternatives

-   Material UI (Rejected: heavy)
-   Chakra UI (Rejected: less design control)

------------------------------------------------------------------------

# 🧠 BACKEND STACK

------------------------------------------------------------------------

## 1. Runtime

-   **Name:** Node.js\
-   **Version:** 20.11.1\
-   **Docs:** https://nodejs.org/en/docs

------------------------------------------------------------------------

## 2. Framework

-   **Name:** Express.js\
-   **Version:** 4.18.2\
-   **Docs:** https://expressjs.com

### Reason

-   Simple and flexible
-   Fast for MVP

### Alternatives

-   NestJS (Rejected: too heavy initially)

------------------------------------------------------------------------

## 3. Database

-   **Name:** PostgreSQL\
-   **Version:** 15.5\
-   **Docs:** https://www.postgresql.org/docs/

### Reason

-   Relational data fits user + playlist model
-   Scalable

### Alternatives

-   MongoDB (Rejected: relational fits better)

------------------------------------------------------------------------

## 4. ORM

-   **Name:** Prisma\
-   **Version:** 5.9.1\
-   **Docs:** https://www.prisma.io/docs

### Reason

-   Type-safe queries
-   Developer-friendly

### Alternatives

-   Sequelize (Rejected: less modern)

------------------------------------------------------------------------

## 5. Caching

-   **Name:** Redis\
-   **Version:** 7.2.4\
-   **Docs:** https://redis.io/docs/

### Reason

-   Fast caching for playlists

### Alternatives

-   In-memory cache (Rejected: not scalable)

------------------------------------------------------------------------

## 6. Authentication

-   **Name:** Supabase Auth\
-   **Version:** 2.39.0\
-   **Docs:** https://supabase.com/docs

### Reason

-   Built-in OAuth
-   Fast integration

### Alternatives

-   Firebase Auth (Rejected: vendor lock)

------------------------------------------------------------------------

## 7. File Storage

-   **Name:** Supabase Storage\
-   **Version:** 2.39.0\
-   **Docs:** https://supabase.com/docs/guides/storage

------------------------------------------------------------------------

## 8. Email

-   **Name:** Resend\
-   **Version:** 3.2.0\
-   **Docs:** https://resend.com/docs

------------------------------------------------------------------------

# 🔐 SECURITY CONFIGURATION

``` env
BCRYPT_ROUNDS=12
JWT_EXPIRY=7d
REFRESH_TOKEN_EXPIRY=30d
RATE_LIMIT=100 requests/min
CORS_ORIGIN=https://vibesync.app
```

------------------------------------------------------------------------

# 🌍 ENVIRONMENT VARIABLES

``` env
# Frontend
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=

# Backend
DATABASE_URL=
REDIS_URL=
JWT_SECRET=
OPENAI_API_KEY=
YOUTUBE_API_KEY=
WEATHER_API_KEY=

# Auth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Email
RESEND_API_KEY=
```

------------------------------------------------------------------------

# 📦 PACKAGE.JSON SCRIPTS

``` json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "test": "jest"
  }
}
```

------------------------------------------------------------------------

# 🔒 DEPENDENCY LOCK (FRONTEND)

``` json
{
  "next": "14.1.0",
  "react": "18.2.0",
  "react-dom": "18.2.0",
  "zustand": "4.4.1",
  "axios": "1.6.7",
  "react-hook-form": "7.49.3",
  "tailwindcss": "3.4.1"
}
```

------------------------------------------------------------------------

# 🔒 DEPENDENCY LOCK (BACKEND)

``` json
{
  "express": "4.18.2",
  "prisma": "5.9.1",
  "pg": "8.11.3",
  "redis": "4.6.11",
  "bcrypt": "5.1.1",
  "jsonwebtoken": "9.0.2"
}
```

------------------------------------------------------------------------

# 🔁 GIT STRATEGY

-   **Branching:**
    -   main → production
    -   dev → staging
    -   feature/\* → new features

------------------------------------------------------------------------

# 🚀 CI/CD SETUP

-   **Platform:** GitHub Actions

Steps: 1. Install dependencies 2. Run lint 3. Run tests 4. Build project
5. Deploy to Vercel

------------------------------------------------------------------------

# 🔄 VERSION UPGRADE POLICY

-   Patch updates: auto (weekly)
-   Minor updates: manual review
-   Major updates: quarterly testing

------------------------------------------------------------------------

# 🧠 FINAL NOTE

This stack is: - scalable\
- production-ready\
- optimized for your skill level
