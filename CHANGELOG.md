# Changelog

Public changelog for the Mind Space demo. Personal features from my private version aren't listed here.

## December 2026
- **Mind Space 3.0, Phase 4: Claude AI built in.** Ask Claude, the flashcard maker, reading questions and other AI helpers now run through the app's own server, with answers that stream in live. The API key stays on the server and never reaches the browser.
- **Mind Space 3.0, Phase 3: email and calendar sync.** The app now has its own Google sign-in (OAuth 2.0): it reads the inbox (read-only), shows calendars, saves drafts for review, and adds events. Tokens are encrypted (AES-256-GCM) before they're stored, and nothing is ever sent or deleted.
- **Mind Space 3.0, Phase 1: it's a real app now.** It moved out of a single page and into its own installable app (PWA) for iPhone, iPad, Mac and Windows, built with Next.js, deployed on Vercel, with a Supabase database. It has its own sign-in, row-level security so each person only sees their own data, private file storage, offline mode and a one-step data import. Next up: email and calendar sync, then AI features.
- **Breathe**: guided breathing (box, 4-7-8, even breath) with an animated bubble and an optional soft tone; calm minutes grow your Self-care plant.
- **Mind Space Wrapped**: a swipe-through story of your month (mood, wins, career, reading, habits, gratitude, calm minutes).
- **Mind Space 2.0**: bold, modern tech look; five "rooms" (Today, Me, Grow, Home, Wellbeing); morning ritual, focus mode and evening wind-down; a growth garden; a talk-to-it command bar.
- **Debt payoff planner**: month-by-month snowball and avalanche simulation with a debt-free date.
- **Job Hunt cleanup**: Active, Follow up, Interviewing and Archive tabs, plus a one-tap archive for stale applications.
- **Speed**: about 30% faster first load.
- **Debug pass**: fixed lost edits, page jumps and lag; cleaned up the layout on mobile.

## November 2026
- Books with star ratings, reading questions and notes.
- Color themes you can save and switch, and a settings page.
- Search across every section.
- Gmail (read-only) and Google Calendar sync, and a daily summary email (private version).
- **v1 launched**: to-dos, mood, books, wins, notes and a job-application tracker.
