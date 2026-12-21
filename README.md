# Queue Management System for an Indonesian Bank: Case Study

> Ticket kiosk, teller panel, waiting-room TV and spoken announcements for bank branches.
> Built with Django between October and December 2026. In active use at five offices, with 7 counters serving about 500 to 600 customers a day.
> The source code is private because it belongs to the client. This page describes the problem, the design and the results.

**Stack:** Python, Django 6, PostgreSQL, server-rendered HTML with plain JavaScript, Web Audio API, Web Workers, Waitress behind Caddy on Windows Server.

![Waiting-room TV with the current number, four counters and a ticker](screenshots/tv.png)

---

## The problem

An earlier trial, built on Google Apps Script, failed in the one place customers notice most: the sound.

- **Calls played late.** A call made at one counter could come out of the speaker about five minutes later, when the customer and the teller had already moved on.
- **The TV stayed silent.** Announcements relied on the browser's text-to-speech, and the TV had no Indonesian voice.
- **Tellers had to switch windows.** They work in the core banking application all day, so a full-page queue panel kept getting buried.

## What I built

| Part | Highlights |
|---|---|
| **Ticket kiosk** | One tap per service, 58 mm receipt layout, opening hours, optional daily quota per service, and rate limiting. |
| **Teller panel** | One main button that follows the workflow: call, start serving, finish and call next. Also recall, skip, call a skipped number again, and break mode. Works with keyboard shortcuts. |
| **Mini panel** | A window of about 310 × 270 pixels that stays on top of other applications, so tellers can call numbers without leaving core banking. |
| **Waiting-room TV** | Text scales to the screen and shrinks only when a name does not fit. Full-screen mode, call history and a ticker that each office can edit. |
| **Announcements** | Indonesian speech assembled from 145 short recordings, with a chime. No text-to-speech is needed on the device. |
| **Reports** | Totals, average waiting and service time by service, office and hour, with CSV export. |

| Teller panel | Mini panel |
|---|---|
| ![Teller panel](screenshots/teller-panel.png) | <img src="screenshots/mini-panel.png" width="310" alt="Mini panel"> |

## Engineering decisions

- **Calls are events, not state.** Every call is stored as its own row, and each screen asks for "everything after the last call I saw". Two tellers pressing the button at almost the same moment produce two announcements, in order.
- **A late announcement is worse than none.** Each call carries its age. If a screen was offline or asleep, calls older than 30 seconds are dropped instead of being played late.
- **Timers that survive background tabs.** Browsers slow down timers in hidden tabs, so polling runs from a Web Worker.
- **Speech without a speech engine.** The server sends a list of clip names, for example "number", "A", "twelve", "please go to", "teller", "one", and the browser joins them with the Web Audio API. Loanwords that the voice model mispronounced were generated from phonemes instead of spelling.
- **Safe under concurrent use.** The counter row is locked while a number is called, and a database constraint keeps ticket numbers unique per office, service and day.
- **Security for a bank network.** Strict Content Security Policy without inline scripts, login lockout, unguessable ticket links, an audit log, role and office permissions, and protection against formula injection in CSV exports.
- **Works on an internal network.** Fonts, audio and scripts are all served by the application, with no CDN.

## Results

- **About 500 to 600 customers a day** across 7 counters (6 teller, 1 customer service) in five offices: the head office, one branch and three cash offices.
- In an automated browser test, an announcement started within about one second of the teller pressing the button.
- 102 automated tests cover ticketing, the teller workflow, announcements, permissions, security and reports.
- About 2,000 lines of application Python, plus templates, styles and JavaScript without a front-end framework.

## My role

<!-- Edit this section to describe your role accurately. -->
Sole developer: requirements, data model, implementation, interface design, automated tests and deployment packaging. I used AI pair-programming tools during development.

## More screenshots

All screenshots use sample data with a fictional brand ("Bank Contoh" means "Sample Bank"). The interface is in Indonesian, the language the users work in.

**Ticket kiosk.** Customers tap a service to take a number.

![Ticket kiosk](screenshots/kiosk.png)

**Reports.** Filter by date and office, then export to CSV.

![Queue report](screenshots/report.png)

---

*The client's name and source code are withheld because they belong to the client. A walkthrough is available on request.*
