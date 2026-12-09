# Mind Space — a personal life OS (demo)

Mind Space is an all-in-one personal dashboard: one place for my day, my goals, my career, my money and my learning. I designed it and built it with **Claude** as my AI collaborator, and I use the real version every day.

![Mind Space preview](docs/preview.png)

**▶ Live demo:** https://assistancebybri-bit.github.io/Mind-Space-Demo/

> This public demo shows the **core features** with **sample data** for a completely made-up person, **Alex Rivera**. None of my personal information is in this repository, and personal features from my private version are left out. Anything you add in the demo saves only in your own browser.

## Why I built it

Mind Space reflects how I think and what works for me. My career, money, learning and wellbeing all affect each other, so they live side by side instead of in separate apps. It isn't meant to be the "right" way to organize a life; it's *my* way, and yours should look like you.

👉 **[Read the story behind Mind Space](STORY.md)** · ✨ **[Build your own Mind Space](BUILD-YOUR-OWN.md)** (no coding needed)

## What's inside

| Area | Features |
|---|---|
| **Today** | Morning ritual, focus mode and evening wind-down; daily intention; at-a-glance stats; search across everything; a "Tell Mind Space" command bar |
| **Productivity** | To-dos with tags and due dates, calendar, habits with streaks, focus timer, weekly review |
| **Career** | Job-application tracker with follow-up and archive tabs, resume vault, interview prep, wins log, degrees and certifications |
| **Learning** | School tracker, study flashcards, reading list with ratings and notes |
| **Money** | Bills, savings goals, and a **debt payoff planner** that simulates snowball vs. avalanche month by month |
| **Wellbeing** | Mood check-ins, gratitude, and **Breathe**: guided breathing with an animated bubble |
| **Progress** | A growth "garden" (levels for each area of life), achievements, reports and KPIs, and a monthly swipe-through **Mind Space Wrapped** |
| **Personalization** | Color themes ("skins"), dark mode, a customizable home screen |

## How it's built

- **One self-contained HTML file**: plain HTML, CSS and JavaScript, no framework and no build step.
- **Built to keep your place**: state is saved as JSON and merged by record ID. Edits save in the background without page jumps.
- **Fast**: cached date and number formatting, and off-screen cards that aren't drawn until you scroll to them. First load is about 30% faster than the earlier version.
- **Accessible and responsive**: works on phone and desktop, in light and dark mode.
- **Tested**: automated browser tests in Playwright click through every page, submit every form, and check for errors on desktop and mobile.
- **Privacy by design**: the public demo is generated from my private version by a build script that swaps in a fictional persona, removes personal features, and scans for personal information before anything is published.

In my private version, Mind Space also connects to Gmail (read-only) and Google Calendar, and has "Ask Claude" features. Those need my accounts, so in this demo they're inactive.

## How I work with AI

I act as product owner, designer and QA lead. I decide what to build, write the requirements, review every change, and test it on my phone and computer. Claude writes and refactors the code. I report bugs, such as lost edits, the page jumping to the top, and lag, and we fix them together.

## Roadmap

- [x] v1: to-dos, moods, books, wins, job tracker
- [x] Gmail and Calendar sync, daily summary email
- [x] Themes, search, faster loading
- [x] Debt payoff planner, Job Hunt cleanup
- [x] **Mind Space 2.0**: bold new look, five "rooms", time-of-day rituals, command bar, growth garden
- [x] Breathe and Mind Space Wrapped
- [ ] A real app with logins, so anyone can make their own

See [CHANGELOG.md](CHANGELOG.md) for details.

## Run it

Open `index.html` in any modern browser. That's it.

---

Made by **Brittany Brown** · [Portfolio](https://assistancebybri-bit.github.io) · [GitHub](https://github.com/assistancebybri-bit) · [LinkedIn](https://linkedin.com/in/brittany-b-192811429)
