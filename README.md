# Kanji Bhai (KanjiDon)

Lightweight, mobile‑first kanji learning app that feels like scrolling social media. Focus on rapid validation, then expand into spaced reviews, stats, and speech/listening drills.

---

## Overview

- Goal: Help beginners learn 100+ common kanji quickly with meme-like cards and micro-quizzes, then grow into a JLPT-aligned trainer.
- Audience: Learners who want a playful, social feed experience instead of heavy flashcard tools.
- Platforms: Android first (Play Store validation), web via Next.js 14.

## Features

- Small Size
- Personal stats (kanji learned, words formed, time spent, rank).
- Level-wise study (JLPT N5→N1 lanes).
- Social media-like feed and interactions.

## Scope

- All Levels of JLPT Covered.
- Tests: Read (recognition), Write (stroke order), Use (word formation/usage).
- Modes: Read Mode, Write Mode, Make Mode (compose words).
- Content style: “100 kanjis = 100 memes” storytelling approach to aid recall.

## Release Roadmap

**Week 1 (Validation build)**

- Ship 100 easy kanji as a scrollable card feed.
- No backend/database; static content bundled.
- Publish to Play Store to validate installs/retention and UX.

**Release 2**

- Basic personal stats: kanji count, word count, total time, rank.
- Auto-quiz scheduler + reminders for learned cards (only for active users initially).

**Later**

- Listening drills (differentiator vs. competitors).
- Speaking/pronunciation checks.
- Chapter-wise quizzes and expanded content beyond kanji.

## Features by Mode

- Flashcards: Tap/flip cards with mnemonic stories and stroke hints.
- Quizzes: Quick read/write/use checks; auto-scheduled in Release 2.
- Games: Shiritori-inspired word chaining for engagement.
- Multi-language UI: Nepali, English, Japanese.
- Communication (future): Lightweight community or DM once core loops are stable.

## Tech Stack

- Framework: Next.js 14 (app router), React 18, TypeScript.
- Styling: Tailwind CSS + daisyUI; Framer Motion for micro-interactions.
- State & Data: TanStack Query, Zustand.
- Rich text/content: React Quill/TinyMCE; Contentful client hooks available.
- PWA: next-pwa; service worker in `public/`.

## Project Structure (abridged)

- Refer To [Filetree](./FileTree.md)

## Run & Develop

Prereqs: Node 18+, Yarn classic.

1. Install deps: `yarn install`
2. Dev server: `yarn dev`
3. Build: `yarn build`
4. Prod serve: `yarn start`

Environment: copy `.env.example` to `.env.local` if/when APIs are wired. Validation build can run without a backend.

Useful scripts:

- `yarn lint` — lint
- `yarn gqlgen` — regenerate GraphQL types
- `yarn format` — prettier format

## Marketing Notes

- Social: Post kanji cards as square “memes” on Facebook/Instagram; include QR to app.
- Shorts/Reels: 5–10s screen-recorded flips of a kanji card.
- Messaging: “Learn kanji like scrolling memes.” Emphasize tiny app size and daily quiz reminders.

## Contributing

- Keep first-launch UX minimal; avoid feature creep before validation.
- Favor small, cacheable assets to keep APK lean.
- When adding new modes or stats, gate behind flags so the validation build stays simple.
