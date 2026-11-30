# Tutora (Toptutor) – Web App

![CI](https://github.com/VietHoangDev1005/Frontend-Tutora/actions/workflows/ci.yml/badge.svg)

Web client of **Tutora / Toptutor**, a K-12 online tutoring platform. Parents and students find and book verified tutors, pay, join live video lessons with a shared whiteboard, and review recordings and AI lesson summaries. Tutors manage onboarding, schedules, lessons and earnings in their own portal.

> **Team project:** built by a 5-person team at FPT University HCMC (May – October 2026). This is a portfolio copy of the team repository; the full commit history is preserved. Backend: [Backend-Tutora](https://github.com/VietHoangDev1005/Backend-Tutora) · Admin CMS: [Frontend-CMS-Tutora](https://github.com/VietHoangDev1005/Frontend-CMS-Tutora). See [My contributions](#my-contributions).

## Tech stack

| Area | Technology |
|---|---|
| Core | React 19, TypeScript, Vite |
| UI | Ant Design 6, Tailwind CSS 4 |
| Routing & API | React Router 7, Axios |
| Realtime | SignalR (session lobby, chat, notifications) |
| Live lessons | Agora RTC / RTM, Netless Fastboard whiteboard |
| Other | Supabase client, MediaPipe, KaTeX, Zalo Mini App build mode |
| Tooling | ESLint, Prettier, Playwright (e2e), GitHub Actions |

## Main features

- **Parents & students**: tutor search and profiles, booking flow (trial lessons, packages, choosing free slots), payment with live countdown, lesson history, recordings and AI summaries, disputes, reschedule proposals, chat and support
- **Tutors**: onboarding and verification, availability and packages, booking management, lesson reports, finance and withdrawals
- **Live lesson**: session lobby with realtime presence, Agora video call, whiteboard, screen sharing, end-session and interruption reporting

## Getting started

Requirements: Node.js 22+.

```bash
npm install
npm run dev        # local dev server
npm run build      # type-check + production build
npm run lint
```

The app reads its API and third-party settings from Vite environment variables (`.env`, git-ignored).

## My contributions

**Nguyễn Viết Hoàng** (≈100 commits). Main areas:

- **Live session & session lobby**: merged end-session / interruption reporting into one flow, screen-sharing banner, faster heartbeat, lobby state sync when a reschedule proposal is rejected, fixed lobby back-navigation loop
- **Session chains**: continuation / relearn badges and grouped chain views for students, parents and tutors; skip-continuation card; chain-aware recording review and timeline
- **Booking & payment**: filtering past time slots by full datetime, fixed `packageId` in free-slot booking mode, payment countdown and expired state, no-show and trial-cancellation windows
- **Tutor portal**: booking decline modal redesign, blocking withdrawals during active disputes, hard delete for fixed-schedule packages, lesson report validation
- **Shared UX**: support chat page, notification dropdown with lazy loading and skeletons, Vietnamese date-time picker, text-overflow fixes

To browse my commits: `git log --author="Nguyễn Viết Hoàng"`

## Team

Nguyễn Viết Hoàng · Lê Thành Công · Dương Thành Phát · Quan (haiquanng) · Khanh Le
