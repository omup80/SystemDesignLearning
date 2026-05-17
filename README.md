# System Design Learning Hub

A structured, session-persistent learning environment for building **25 distributed systems** from scratch — one project at a time — while systematically mastering OOP design patterns, SOLID principles, and distributed systems concepts.

> Built for use with **Claude Code (claude.ai/claude-code)** — the AI coding CLI that reads `CLAUDE.md` files to maintain context across sessions.

---

## What Problem Does This Solve?

When you learn by building many separate projects over months, you lose context constantly:
- AI coding assistants forget your conventions when you switch projects
- Progress is scattered across notes, READmills, and memory
- Design patterns and principles you learned in project 3 aren't reinforced in project 12
- You repeat the same mistakes because there's no single "lessons learned" log

**This repo solves all of that** by acting as a persistent learning hub that gets imported into every project you build.

---

## How It Works

```
SystemDesignLearning/          ← This repo (your learning hub — not code)
├── CLAUDE.md                  ← Master context file: conventions, workflow, tools
├── LEARNING_TRACKER.md        ← All 25 systems, patterns, and concepts tracked here
├── README.md                  ← This file
└── .claude/
    └── skills/
        ├── oop-patterns/      ← Design patterns reference (Strategy, Factory, Observer…)
        ├── distributed-concepts/ ← CAP, consistent hashing, rate limiting…
        └── code-review/       ← Checklist skill for reviewing code quality
```

Each real project you build lives in its **own separate repo**. That project's `CLAUDE.md` contains just two lines:

```
@~/SystemDesignLearning/CLAUDE.md
@~/SystemDesignLearning/LEARNING_TRACKER.md
```

This means every time you open any project, Claude Code automatically loads:
- Your coding conventions
- Your session workflow
- Your full progress tracker
- Links to all your reference skills

---

## The Learning Strategy

### Phase-Based Progression
Systems are ordered intentionally across 8 phases — each phase builds on the previous one:

| Phase | Focus | Systems |
|-------|-------|---------|
| 1 — Foundations | Redis, distributed state, hashing, CAP | Rate Limiter, Unique ID Generator, Consistent Hashing, Key-Value Store |
| 2 — Core Web Services | Caching, sharding, read/write patterns | URL Shortener, Web Crawler, Search Autocomplete |
| 3 — Communication | Pub/sub, fan-out, WebSocket | Notification System, Message Queue, Chat, News Feed |
| 4 — Storage & Observability | Object storage, file sync, time-series | S3-like Storage, Google Drive, Metrics & Alerting |
| 5 — Location & Real-time | Geospatial, real-time at scale | Proximity Service, Nearby Friends, Google Maps |
| 6 — Large-Scale Media | CDN, transcoding, stream processing | YouTube, Ad Click Aggregation |
| 7 — Complex Transactional | Locking, concurrency, distributed transactions | Hotel Reservation, Email Service, Gaming Leaderboard |
| 8 — Financial Systems | ACID, idempotency, order matching | Payment System, Digital Wallet, Stock Exchange |

### Session Workflow (enforced via `CLAUDE.md`)
1. **You design first** — write your classes, architecture, relationships
2. **Claude reviews your design** — spots SOLID violations, suggests patterns
3. **Agree on the design** — before any code is written
4. **Claude checks dependencies** — confirms tools are installed
5. **Implement with explanations** — every design decision is explained
6. **Write tests** — unit + integration, happy path + edge cases
7. **Update the tracker** — `LEARNING_TRACKER.md` is updated at the end of every session

---

## How to Use This for Your Own Learning

### Step 1 — Clone this repo to your machine
```bash
git clone https://github.com/omjitsingh2008/SystemDesignLearning.git ~/SystemDesignLearning
```
> Change the path if you want it somewhere other than your home directory.

### Step 2 — Adapt the master `CLAUDE.md` to your stack
Open `CLAUDE.md` and update:
- **Language & Framework** — replace Kotlin + Spring Boot with your stack (Java + Spring, Python + FastAPI, Go + Gin, etc.)
- **Coding Conventions** — update to match your language's idioms
- **Testing Rules** — replace MockK/JUnit with your test framework
- **Package Structure** — adapt the directory layout to your language's conventions
- **Tools Installed** — list the tools you actually have

### Step 3 — Adapt the skills to your stack
The `.claude/skills/` folder contains reference knowledge files. The patterns and concepts are universal — but the code examples are in Kotlin. If you use a different language, update the examples in:
- `.claude/skills/oop-patterns/SKILL.md` — replace Kotlin examples with your language
- `.claude/skills/distributed-concepts/SKILL.md` — already language-agnostic theory
- `.claude/skills/code-review/SKILL.md` — update convention checks to match your stack

### Step 4 — Update your system selection and order
`LEARNING_TRACKER.md` has 25 systems that are good for learning distributed systems in general. You can:
- Remove systems that don't interest you
- Add systems relevant to your domain (e.g. add an auth service, a recommendation engine)
- Change the phase ordering if you have a different starting point

### Step 5 — Create your first project
When you're ready to build your first system, create a new folder/repo for it:
```bash
mkdir ~/projects/rate-limiter
cd ~/projects/rate-limiter
```

Create a `CLAUDE.md` in that project with just:
```
@~/SystemDesignLearning/CLAUDE.md
@~/SystemDesignLearning/LEARNING_TRACKER.md
```
> Adjust the path if you cloned this repo somewhere other than `~/SystemDesignLearning`.

Then open that project in Claude Code (`claude` in the terminal) and say:  
**"Let's start the Rate Limiter. Here's my initial design: ..."**

### Step 6 — At the end of every session
Ask Claude to update `LEARNING_TRACKER.md`. Since it's @imported into every project, progress is tracked in one place — no matter which project you're currently in.

---

## Skills — How to Use Them

Skills are on-demand reference files Claude loads only when needed. They don't pollute the context on every session — you call them explicitly:

| Skill | How to invoke | What it does |
|-------|---------------|--------------|
| `oop-patterns` | "Load the oop-patterns skill" | Shows all 9 patterns with code examples |
| `distributed-concepts` | "Load the distributed-concepts skill" | CAP, consistent hashing, rate limiting algorithms, etc. |
| `code-review` | "Run a code review" | Checks SOLID violations, patterns, conventions, test coverage |

---

## Tracking Progress

`LEARNING_TRACKER.md` tracks everything in one place:
- ✅ / ⏳ status for all 25 systems
- Design patterns: which ones you've used and where
- SOLID principles: which ones you've practiced and where
- Distributed concepts: what you've learned and the key insight
- **Mistakes Log** — running log of mistakes + how they were fixed (great for revision)
- **Revision Notes** — quick-reference notes worth re-reading before an interview

---

## The `@import` Pattern Explained

Claude Code supports `@filename` syntax in `CLAUDE.md`. This means a project-level `CLAUDE.md` can reference files outside its own repo:

```
# my-project/CLAUDE.md

@~/SystemDesignLearning/CLAUDE.md       ← loads conventions, workflow, tools
@~/SystemDesignLearning/LEARNING_TRACKER.md  ← loads full progress context
```

Claude reads all imported files as if they were inline — so it knows your conventions AND your full history from the very first message of every session.

---

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) installed (`npm install -g @anthropic-ai/claude-code`)
- A Claude account (Pro plan recommended for longer context)
- Git
- Your language runtime + build tool (Java/Kotlin + Gradle, Python + pip, Go, etc.)
- Docker (for running Redis, PostgreSQL locally during development)

---

## Credits

Built by [Omjit](https://github.com/omjitsingh2008) as a personal distributed systems learning journey.  
Goal: 25 systems in 3–7 months | Started: March 2026

Feel free to fork, adapt, and use this for your own learning. If you improve the skills or add new systems, PRs are welcome.
