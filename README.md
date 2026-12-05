# SocoCheck · UX/UI case study

A web app that connects pool lifeguards with the company that manages their pools. Lifeguards clock in and out from their phone in one tap; managers run staff, pools and working-time records from a dashboard that works on desktop and on the phone.

This repository is the **portfolio case study**: research, design decisions, screenshots and the first clickable prototype. The production code lives in a private repository.

## The problem

Spanish law requires companies to record every worker's daily start and end time and keep it for 4 years. The company behind this project had a web-based clock-in tool that **nobody actually used**: lifeguards work outdoors, in the sun, with wet hands, and the tool was built for an office.

**Design goal:** make clocking in so fast that lifeguards barely need to look at the phone, and give managers a reliable legal record without extra work.

## Process

| Step | Document |
| --- | --- |
| Problem statement | [problem-statement.md](docs/process/problem-statement.md) |
| Anonymous survey (before interviews) | [survey.md](docs/process/survey.md) |
| Interview guide | [interview-guide.md](docs/process/interview-guide.md) |
| Personas | [personas.md](docs/process/personas.md) |
| User flows | [user-flows.md](docs/process/user-flows.md) |
| Information architecture | [information-architecture.md](docs/process/information-architecture.md) |
| Design system | [design-system.md](docs/process/design-system.md) |
| Screen decisions | [screens.md](docs/process/screens.md) |
| **Decision log (31 decisions, with what was discarded and why)** | [decisions.md](docs/process/decisions.md) |

The research and decision documents are written in Spanish, the language of the users.

## Key decisions

- **From personal notebook to team tool** (D8). The first idea was an app for one lifeguard; research showed the real pain was between lifeguards and the company.
- **One tap to clock in, server time only** (D14, D28). The clock-in button is the only yellow element in the app. The time is always set by the server, never by the phone, and records can't be edited from the app, so the log has legal value.
- **No public sign-up** (D22–D25). The manager imports the staff list from Excel and shares one activation link through WhatsApp. Each lifeguard activates their account with their national ID + social security number, which is only stored as a fingerprint.
- **Two audiences, one white-label brand** (D20, D30). The lifeguard screen is a minimal mobile view designed for direct sunlight. The manager dashboard is designed for desktop but collapses into a mobile menu with tables that turn into cards, because managers move between pools all day. No company logo, no emojis: SVG icons only.
- **Less is more on the lifeguard side** (D29). Their screen shows only their pool, a "directions" link and the clock-in button. An embedded map was tried and removed: it took too much space and loaded third-party cookies.
- **Shifts are a plan, clock-ins are the record** (D32). The dashboard crosses today's shifts with real clock-ins to answer one question at a glance: is everyone where they should be? Shifts can be edited; clock-ins never are.
- **Lifeguards share out the shifts themselves** (D33, D34, D35). Research showed that the monthly rota is agreed by the lifeguards in WhatsApp, not by the manager. So the app doesn't try to replace that conversation. Each day is split into a morning and an afternoon shift, set by the pool's opening hours. The manager only says what needs covering. Lifeguards see the month as a calendar and record the result with one tap: take a free shift, drop one, or offer it to a coworker, who has to accept it (until then it stays with the giver, so the pool is never left uncovered). A WhatsApp button takes them straight to that coworker's chat, and it only appears if the coworker allowed it. The manager doesn't approve anything, but every change is logged and shows up on the manager's dashboard.
- **Rules live in the database** (D34). Lifeguards can't write to the shifts table directly: checked server functions make sure the shift is theirs, the coworker works at that pool and has an active account, and the shift hasn't started yet.

## Screenshots

Lifeguard screens are taken on a phone-sized screen; manager screens on a desktop.

| Sign in (desktop) | Sign in (mobile) |
| --- | --- |
| ![Sign-in screen on desktop](screenshots/login-escritorio.jpg) | ![Sign-in screen on mobile](screenshots/login-movil.jpg) |

### Lifeguard (mobile)

| Clock in | Month at a glance | One day |
| --- | --- | --- |
| ![Lifeguard home: pool, who else works today and the yellow clock-in button](screenshots/socorrista-fichar.jpg) | ![Monthly calendar with each person's initials per morning and afternoon, and the count of days each one has this month](screenshots/socorrista-calendario.jpg) | ![Day detail with that day's shifts and the option to pass one to a coworker](screenshots/socorrista-dia.jpg) |

| Water checks | My hours | Requests |
| --- | --- | --- |
| ![Water check form with pH, free chlorine and filtered water, plus today's checks with an out-of-range warning](screenshots/socorrista-agua.jpg) | ![The lifeguard's own clock-ins with total hours and a pending correction request](screenshots/socorrista-horas.jpg) | ![Request screen with supplies to ask for and a ready-made message](screenshots/socorrista-pedir.jpg) |

| My profile |
| --- |
| ![Profile screen with the initials circle colour and personal details](screenshots/socorrista-perfil.jpg) |

### Manager (desktop)

| Dashboard | Weekly shifts |
| --- | --- |
| ![Manager dashboard with today's figures, shifts crossed with clock-ins and the shift changes made by lifeguards](screenshots/jefe-panel.jpg) | ![Weekly view of one pool with a morning and an afternoon slot per day and how shifts are split](screenshots/jefe-turnos.jpg) |

| Clock-ins and corrections | Water checks |
| --- | --- |
| ![Clock-in records with a pending correction request to apply or reject, filters and CSV export](screenshots/jefe-fichajes.jpg) | ![Water check log for all pools with an out-of-range chlorine value and CSV export](screenshots/jefe-agua.jpg) |

| Inviting the staff |
| --- |
| ![WhatsApp invite dialog that opens a chat with each lifeguard still to activate, one after another](screenshots/jefe-invitar.jpg) |

## First prototype

The [clickable HTML prototype](https://guille22aa.github.io/sococheck-portfolio/prototype/) (v0, under the earlier working title "Vigía") was used to test the flows before writing the real app (D16).

## Stack

React + Vite + Tailwind CSS, Supabase (Postgres with row-level security, Auth, Edge Functions), EU region. Mobile-first, accessible (Atkinson Hyperlegible, 18px minimum text, 56px touch targets, WCAG AA contrast).

## Status

In progress: staff import, account activation, sign-in, pools with opening hours, clock-in/out with CSV export, the manager dashboard, morning/afternoon shifts, the lifeguard's monthly calendar with shift swaps (accepted by the coworker), their own hours with CSV download, clock-in corrections approved by the manager with an audit trail, water checks (pH, chlorine, filtered water) with reminders and CSV export, guided WhatsApp invites, in-app reminders, a red 112 button and an installable app (PWA) are working. Requests (supplies, storm closures, incidents) are built but locked until the company phone can be configured. Next: company phones, push notifications, automatic backups and data retention.
