# Chennai Student Companion — Circle

Circle is a student-life product prototype for navigating Chennai with practical, low-friction help in one place.

## What it is

A single mobile-first experience for students to find affordable food, messes, laundry and late-night options; translate everyday English into spoken Tamil; compare local travel options; discover budget-friendly places; and build progress through lessons, quizzes and XP.

The product is designed around one question: **What do I need to do in Chennai right now?**

## Product areas

| Area | Purpose |
|---|---|
| Eat | Food, mess and tiffin discovery with price, timings, ratings and directions |
| Live | Laundry and daily-life services with student-focused details |
| Speak | English to Tamil translation, phrasebook, scenarios, lessons and quiz |
| Move | Route choices and a distance-based cost calculator |
| Explore | Budget-friendly places and student hangouts |
| Profile | Saved places/phrases, XP, streaks and progress |

## Tech stack

- Next.js App Router + TypeScript
- Tailwind CSS
- Supabase for data, authentication and persistence
- Browser speech APIs for voice interaction
- Optional server-side AI translation route

## Run locally

~~~bash
npm install
npm run dev
~~~

Open http://localhost:3000.

Environment variables belong in a local .env.local; never commit secrets.

## Project notes

The repository includes the product brief, design system, demo sprint plan and agent instructions so the build can be understood and continued by another developer.

This is a student-focused product prototype, not a claim that prices, ratings or service availability are permanently verified.
