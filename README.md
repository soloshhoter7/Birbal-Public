# Birbal

**A personal AI agent that lives on your Mac and gets real things done on real websites and apps, always stopping before it pays, sends or deletes anything.**

https://github.com/user-attachments/assets/e87c26b3-f48b-4df4-8438-5a100ea589ea

<sub>90-second demo · <a href="video/birbal-showcase.mp4">full-quality 1080p version</a></sub>

Everyday life admin is spread across dozens of sites and apps: groceries, cabs, tickets, flight prices, bank alerts,
job outreach, sign-in codes. Each one is small, but together they eat hours. General "computer-use" agents are too
slow and too careless to trust with your accounts and money. Birbal is a single-user agent built to be trusted with
a real life. It works in its own visible browser like a person would, asks before anything it can't take back, keeps
sensitive data on the Mac, and measures its own reliability every day.

> This is a showcase of a private project. The source code is not public; the numbers below were measured from the
> repository with the commands in [`docs/stats.md`](docs/stats.md).

<p align="center">
  <img src="docs/screenshots/02-today.png" width="200" alt="Today screen" />
  <img src="docs/screenshots/03-ask-action-plan.png" width="200" alt="Ask screen with an action plan" />
  <img src="docs/screenshots/05-daily-test-suite.png" width="200" alt="Daily test suite" />
  <img src="docs/screenshots/06-privacy-center.png" width="200" alt="Privacy Center" />
</p>

---

## By the numbers

| | |
|---|---|
| Code | **~213k** non-blank lines: Python 114,874 · Java 65,941 · TypeScript 19,804 · Swift 12,661 |
| Workflows | **47** registered workflows in 20 areas, built from **23** shared skill modules |
| Tests | **3,546** test methods in 336 files (2,542 Python, 1,004 Java) |
| Sites | **13** sites signed in right now; learnt sign-in routes for **14** real sites |
| Daily suite | **47** daily runs, **277** live cases on 20 sites; reliability **67.0% → 73.3%** (29 Oct to 25 Nov 2026) |
| Privacy | Computed privacy score **86 / 100** (goal: 90) |
| History | **208** commits, 19 Aug to 19 Nov 2026, built solo |

---

## What it does

### Agent pipeline v2 (LangGraph)
- A typed workflow is a list of steps (action, selection, wait, conditional) run by a **LangGraph state graph** of
  observe, plan, act, verify and transition nodes.
- Most steps need **no LLM call at all**: navigation, value and table extraction, structural selection and
  branching are deterministic. An LLM is called only for grounded selection (one bounded call) or as a fallback planner.
- Every press is checked: did the page actually change the way it should? If not, it re-finds the control and retries
  once, then stops with a plain reason and a screenshot.
- **Natural language in, typed actions out.** What you say is routed by an LLM planner into a *closed* catalog of
  workflows and shown as a draft you can run, schedule or discard. Text can never pick a module or a command.
- Deterministic **risk tiering** puts a confirmation gate in front of anything that commits.

### Orders and bookings, up to the payment and never past it
Groceries (Blinkit, Instamart), food (Swiggy, EatClub), rides (Uber, Rapido), tickets (BookMyShow, District) and
flight-price watching (Cleartrip). Each flow empties old carts first, reconciles the basket with what you asked for,
and stops at the UPI QR, which is decoded and checked: it must be a real `upi://pay` link for the basket's amount.

### Sign-in skill with LLM-first screen reading
- An LLM reads each sign-in screen and picks **one move from a fixed menu**. A fence of hard-coded rules refuses moves
  you never want (payments, passkeys, marketing boxes, a password while a code is on offer) and says why.
- Your number, codes and passwords are typed by Birbal itself; the model only says *where*. Codes come from the Mac's
  Messages or Gmail; passwords come from the Keychain, and only with your yes.
- What worked is remembered per site and replayed next time with no model call.
- Every website workflow checks it is signed in as its first step, and signs in again if a site asks partway through.

### Hand: you take over just for the robot check
When a CAPTCHA appears, Birbal fills in everything else, then streams its browser tab to your phone over a WebSocket.
You tap the tick, and Birbal submits and carries on. Hand is refused on payment pages.

### Privacy gateway and vault, with Secure Enclave pairing
- A **privacy gateway** decides what may leave the Mac. A local model (gemma3 via Ollama) is the first layer,
  followed by patterns, vault values and a tripwire. It fails closed, and is checked against a 300-case privacy test set.
- Chats, mail and documents are read with the local model only. The cloud model sees masked text.
- Sensitive memories are sealed in a **vault** that opens with Face ID / Touch ID.
- The iPhone and Mac are **paired with Secure Enclave keys**: each device proves itself with a hardware-bound key,
  not its network address. Approvals are signed by the device.
- A Privacy Center computes a live score (86/100 today) and lists what is left to fix.

### LinkedIn career suite
Job finding, fit ranking by an LLM judge, referral outreach with human-like pacing (random 45–150 s gaps, weekly
caps), network sync and a conversation tracker that knows where each chat stands. Drafts are approve-only.

### Voice
An Apple Shortcut gives the same powers as the Ask tab, end to end. It follows a run after a spoken yes, reads the
run's questions aloud with numbered options, maps spoken answers and corrections, and offers memories. Codes and
passwords are never taken by voice.

### iOS and Mac apps
- **iPhone app** (Expo / React Native): Today, Journal, Activity, Goals and Ask tabs, Live Activities for running
  tasks, push notifications, the Hand screen, a Privacy Center, and Face ID lock.
- **Mac menu-bar app** (SwiftUI): supervises the server, memory sidecar and Ollama; holds the macOS permissions;
  global hotkeys to log and to ask; a Doctor that checks the whole setup.
- **Mac skills** through AppleScript and Accessibility: Calendar, Reminders, Notes, Files, Messages, Mail, phone
  calls, Zoom. Sending, calling and deleting always ask first.

### Scheduled workflows and noticing
Any schedulable workflow runs once or daily. Background readers turn bank alert e-mails into a spending log, sort
the inbox, watch Amazon/Flipkart prices and ticket openings, build a morning digest, and suggest "leave by" times
from the calendar and Google Maps. A run that would need you stops and says what it needs.

### Daily test suite and its reliability score
- Every day at 5 pm Birbal runs a suite of **live** cases chosen from its failure history, with fresh, randomized
  values (a different restaurant, route or show each time), up to the payment step. Then it cleans up after itself.
- A reliability formula scores each run (done 1, done after the fallback walker took over 0.75, not available and
  reported plainly 1, failed 0). It weights recent runs more (7-day half-life), adds a prior so one lucky run can't
  read 100%, and weights each task by how often it is actually used.
- Every fixed live failure becomes a permanent **replay test** on saved pages, proven to fail on the old code.

---

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    phone["📱 iPhone app<br/>Expo · React Native<br/>Live Activities · Face ID"]
    mac["🖥️ Mac menu-bar app<br/>SwiftUI · Doctor"]
    voice["🎙️ Voice<br/>Apple Shortcut"]
  end

  subgraph Mac["Owner's Mac"]
    server["☕ Control plane<br/>Spring Boot · SQLite<br/>tasks · schedules · suite · push"]
    gateway["🛡️ Privacy gateway<br/>local model + rules<br/>vault · Secure Enclave"]
    planner["🧭 Ask planner<br/>closed workflow catalog"]
    agent["🐍 SoundAgent<br/>Python · LangGraph pipeline v2<br/>flowkit · skills"]
    browser["🌐 Visible Chrome<br/>(own signed-in profile)"]
    macapps["Mac apps<br/>AppleScript · Accessibility"]
    memory["🧠 Memory sidecar<br/>Mem0 · Qdrant"]
    ollama["Ollama<br/>gemma3 · embeddings"]
  end

  cloud["☁️ Cerebras<br/>gpt-oss-120b"]

  phone -- "HTTPS + device key" --> server
  mac --> server
  voice --> server
  server --> planner
  server -- runs --> agent
  agent -- "progress · questions" --> server
  agent --> browser
  agent --> macapps
  server <--> memory
  memory --> ollama
  gateway --> ollama
  server --> gateway
  agent --> gateway
  gateway -- "masked text only" --> cloud
  phone <-. "Hand: live tab over WebSocket" .-> server
```

- **One desktop, one worker:** browser and Mac workflows share your screen, so they run one at a time.
- **Two models by sensitivity:** a fast cloud model for reasoning over masked text; a local model for anything personal.
- **Paced like a person:** every press waits 2–3 seconds, typing goes key by key, there are minutes between runs on
  the same site, and the browser is never headless on real websites. Sites block bots; Birbal doesn't look like one.

---

## Tech stack

| Layer | Technologies |
|---|---|
| Agent | Python 3.11, LangGraph, Playwright (Chrome), PyObjC, AppleScript / Accessibility, Ultralytics YOLO |
| Control plane | Java 17, Spring Boot 3, SQLite, WebSockets, APNs |
| iPhone | Expo SDK 54, React Native, TypeScript, expo-router, Swift native module (Live Activities, Secure Enclave) |
| Mac | Swift, SwiftUI menu-bar app, Secure Enclave, Keychain |
| Models | Cerebras (gpt-oss-120b; a vision model where needed), Ollama (gemma3, nomic-embed-text) |
| Memory | Mem0, Qdrant (embedded), FastAPI |
| Networking | Tailscale |
| Testing | unittest + replay tests on saved pages, JUnit 5, offline QR lab, live daily suite |

---

## Screens

| | | |
|---|---|---|
| ![Lock](docs/screenshots/01-face-id-lock.png) | ![Today](docs/screenshots/02-today.png) | ![Ask](docs/screenshots/03-ask-action-plan.png) |
| Face ID lock | Today: digest and a commute suggestion | Ask: a ready, read-only action plan |
| ![Activity](docs/screenshots/04-activity.png) | ![Suite](docs/screenshots/05-daily-test-suite.png) | ![Privacy](docs/screenshots/06-privacy-center.png) |
| Activity: suite, price watches, recent runs | Daily test suite with randomized cases | Privacy Center with live score |
| ![Sign-ins](docs/screenshots/07-website-signins.png) | ![Price watch](docs/screenshots/08-price-watch.png) | ![Goals](docs/screenshots/09-goals.png) |
| Sign-in status across 13 sites | Price watch history | Goals and habits from the life log |

---

## Principles built into the code

- **Never pays.** Flows stop at the UPI QR or payment page.
- **Asks before anything irreversible:** sending, calling, deleting, booking.
- **No silent substitutes:** the cart must match what you asked for; "booked" is only said when the site confirms it.
- **Secrets stay out of models and logs:** codes and passwords are typed by code, never shown to a model, never traced.
- **Every failure becomes a test.**

---

*Built by Shubham Sharma.*
