# Mind Space — a personal life OS (demo)

Mind Space is an all-in-one personal dashboard: one place for my day, my goals, my money, my reading and my reflection. I designed it and built it with **Claude** as my AI collaborator, and I use the real version every day.

![Mind Space preview](docs/preview.png)

**▶ Live demo:** https://assistancebybri-bit.github.io/Mind-Space-Demo/

> This demo runs on **sample data** for a completely made-up person: **Alex Rivera**, a Denver graphic designer moving into UX design. Alex's job, schooling, money, astrology chart, affirmations and everything else are fictional and different from mine. None of my personal information is in this repository. Anything you add in the demo saves only in your own browser.

## Why I built it

Mind Space is a reflection of my mind: how I see the world and what works for me. My career, money, school, faith, moods, the moon and my energy all connect, so here they live side by side. It isn't meant to be the "right" way to organize a life; it's *my* way, and yours should look like you.

👉 **[Read the full story behind Mind Space](STORY.md)**, including how to start your own.

## What's inside

| Area | Features |
|---|---|
| **Today** | Daily intention, mood check-in, at-a-glance stats, levels and badges, search across everything |
| **Productivity** | To-dos with tags and due dates, calendar, habits with streaks, focus timer, weekly review |
| **Career** | Job-application tracker with follow-up and archive tabs, interview prep, wins log, degrees and certifications |
| **Money** | Bills, savings goals, and a **debt payoff planner** that simulates snowball vs. avalanche month by month |
| **Mind & spirit** | Journal and notes, gratitude, books with ratings and notes, affirmations, a guided **7-chakra activation flow**, and **Breathe**: guided breathing with an animated bubble and soft chakra tones |
| **Astrology engine** | Live planet positions, moon phase and rise/set times, retrogrades and stations, whole-sign houses, a natal chart wheel, and a full **Vedic (sidereal) chart** with nakshatras, panchang, dasha periods and Sade Sati, all calculated in the browser |
| **Rituals & recaps** | Morning ritual, focus mode and evening wind-down; a growth garden; a monthly swipe-through **Mind Space Wrapped** |
| **Personal** | Color themes ("skins"), dark mode, cycle tracking, meal planning |

## How it's built

- **One self-contained HTML file**: plain HTML, CSS and JavaScript, no framework and no build step.
- **Astronomy math in the browser**: low-precision orbital formulas for the Sun, Moon and planets (accurate to about a degree), plus the Lahiri ayanamsa for Vedic positions.
- **Built to keep your place**: state is saved as JSON and merged by record ID. Edits save in the background without page jumps.
- **Fast**: cached date and number formatting, and off-screen cards that aren't drawn until you scroll to them. First load is about 30% faster than the earlier version.
- **Tested**: automated browser tests in Playwright click through every page, submit every form, and check for errors on desktop and mobile.

In my private version, Mind Space also connects to Gmail (read-only) and Google Calendar, and has "Ask Claude" features. Those need my accounts, so in this demo they're inactive.

## How I work with AI

I act as product owner, designer and QA lead. I decide what to build, write the requirements, review every change, and test it on my phone and computer. Claude writes and refactors the code. I report bugs, such as lost edits, the page jumping to the top, and lag, and we fix them together.

## Roadmap

- [x] v1: to-dos, moods, books, cycle, wins, job tracker
- [x] Gmail and Calendar sync, daily summary email
- [x] Skins, search, music
- [x] Astrology 2.0, Vedic charts, debt planner, chakra flow
- [x] **Mind Space 2.0**: bold new look, five "rooms", time-of-day rituals, command bar, growth garden
- [x] Breathe and Mind Space Wrapped
- [ ] A real app with logins, so anyone can make their own

See [CHANGELOG.md](CHANGELOG.md) for details.

## Run it

Open `index.html` in any modern browser. That's it.

---

Made by **Brittany Brown** · [GitHub](https://github.com/assistancebybri-bit) · [LinkedIn](https://linkedin.com/in/brittany-b-192811429)
