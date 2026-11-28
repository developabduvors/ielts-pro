# IELTS Pro

An IELTS preparation LMS: students practice Reading, Listening, Writing and full mock tests, while teachers manage content, students and writing reviews from an admin workspace.

**Live demo:** https://ielts-pro-web.vercel.app

## Features

**Student portal**
- Dashboard with skill cards, band progress and recent attempts
- Practice by skill, full mock exams and a timed exam-style test player
- Question navigator, answer sheet and live writing word count
- Results history and analytics
- Private, teacher-issued Student Access ID login with revocable device sessions

**Admin workspace (`/admin`)**
- Teacher dashboard with stats and recent submissions
- Content Studio: lessons, publishing controls, task visibility
- Full Test Builder with JSON import and audio upload (Supabase Storage)
- Student roster, groups and writing review queue

## Tech stack

Next.js (App Router) · React · TypeScript · Supabase (Postgres, Storage) · npm workspaces monorepo

## Project structure

```
apps/web/          Next.js app — student site at "/", admin at "/admin"
packages/shared/   shared types and Supabase helpers
packages/ui/       shared UI components
supabase/          SQL migrations
docs/              QA, testing, security and import docs
```

## Getting started

```bash
git clone https://github.com/developabduvors/ielts-pro.git
cd ielts-pro
npm install
cp .env.example .env.local   # fill in Supabase keys and session secrets
npm run dev
```

Other scripts: `npm run typecheck`, `npm run lint`, `npm run test:smoke`.

Deployment notes: see [DEPLOYMENT.md](DEPLOYMENT.md).
