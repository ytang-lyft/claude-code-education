# Claude Code Education

## Driver: ytang

## Contributors:
* Server: ytang

## Team: Developer Experience

## Start Date: 2026-02-27

**Sizing:** M

## Status: Draft

## Focus: Full Stack (CLI + Python backend)

## Last Modified: 2026-02-27

## Explicit Approver(s):
* Driver: ytang — Not started

## Linked Docs:
* Related Tech Specs: N/A

## Project Tags: developer-experience, education, claude-code

---

## Summary

`claude-code-education` is a GitHub repository that teaches intermediate engineers how to leverage Claude Code across the full software development lifecycle. Users clone the repo, which contains a fictional ride-sharing backend (`RideShare Inc.`), and run `/mission` skills directly inside their Claude Code session. The skills guide them through building a promo/referral codes feature from ticket to merged PR — covering planning, design, implementation, testing, code review, and shipping.

v1 ships one end-to-end mission. The fictional domain (ride-sharing) is realistic enough to feel like real work and familiar enough to require zero onboarding. Every stage of the mission teaches a distinct set of Claude Code workflows by having users *do* the work, not read about it.

---

## Motivation

Claude Code has comprehensive documentation for getting started but almost no structured content for engineers who already use it and want to level up. The gap is not awareness — it is *workflow depth*. Engineers who use Claude Code daily often default to simple back-and-forth prompting without discovering higher-leverage patterns: using slash commands to chain workflows, leveraging skills for repeatable tasks, driving an entire TDD cycle without leaving the terminal, or using `/commit-push` to go from implementation to open PR in one shot.

Existing tutorials cover individual features in isolation. No structured resource walks an engineer through a realistic feature end-to-end using Claude Code as the primary tool at every stage. This repo fills that gap. The expected outcome is that engineers who complete the mission leave with 3–5 concrete workflow habits they apply to their daily work the next day.

---

## Goals

### Success Criteria
- A user with intermediate Claude Code experience (uses it daily, knows basic prompting) can complete the full mission in under 90 minutes
- The mission covers all 6 SDLC stages: Plan, Design, Build, Test, Review, Ship
- Each stage demonstrates at least 2 distinct Claude Code techniques not obvious to a casual user
- The fictional codebase is realistic enough that users can't tell it isn't a production repo on first glance
- The repo is self-contained: no external accounts, no API keys, no infrastructure required beyond `git clone` and opening Claude Code

### Non-goals
- v1 does not include a web UI, scoring system, or progress persistence
- v1 does not cover Claude Code features specific to IDE integrations (VS Code, JetBrains)
- v1 does not include missions for other SDLC scenarios (incident response, large refactors, onboarding to an unfamiliar codebase)
- v1 does not teach Claude Code API or agent SDK usage

---

## Architecture Overview

### System Components

```mermaid
graph TD
    A[User clones repo] --> B[Opens Claude Code in repo root]
    B --> C[Runs /mission]
    C --> D{Stage Router}
    D --> E[Stage 1: /mission-plan]
    D --> F[Stage 2: /mission-design]
    D --> G[Stage 3: /mission-build]
    D --> H[Stage 4: /mission-test]
    D --> I[Stage 5: /mission-review]
    D --> J[Stage 6: /mission-ship]
    E --> K[Fictional Codebase: app/]
    F --> K
    G --> K
    H --> L[Test Suite: tests/]
    I --> K
    J --> M[Git: commit + PR]
```

### Repository Structure

```
claude-code-education/
├── app/                        # Fictional ride-sharing backend
│   ├── models/
│   │   ├── ride.py             # Ride model with status state machine
│   │   ├── user.py             # Rider model
│   │   ├── driver.py           # Driver model
│   │   └── pricing.py          # Base pricing logic
│   ├── services/
│   │   ├── ride_service.py     # Core ride lifecycle logic
│   │   ├── pricing_service.py  # Fare calculation
│   │   └── driver_service.py   # Driver matching
│   ├── routes/
│   │   ├── rides.py            # Ride endpoints
│   │   └── users.py            # User endpoints
│   └── main.py                 # FastAPI app entry point
├── tests/
│   ├── conftest.py             # Shared fixtures
│   ├── test_ride_service.py
│   └── test_pricing_service.py
├── .claude/
│   └── skills/
│       ├── mission.md          # Entry point: briefing + stage router
│       ├── mission-plan.md     # Stage 1: write the tech spec
│       ├── mission-design.md   # Stage 2: explore codebase, plan approach
│       ├── mission-build.md    # Stage 3: implement promo codes
│       ├── mission-test.md     # Stage 4: TDD the feature
│       ├── mission-review.md   # Stage 5: review your own code
│       └── mission-ship.md     # Stage 6: commit, push, open PR
├── docs/
│   └── tech-specs/
│       └── claude-code-education.md   # This file
├── requirements.txt
└── README.md
```

### Mission Flow

Each skill is a markdown file in `.claude/skills/` and is invoked as a slash command inside Claude Code. Skills provide the narrative context (the "ticket"), the learning objectives for the stage, and specific instructions that require the user to use particular Claude Code features.

```mermaid
sequenceDiagram
    participant U as User
    participant CC as Claude Code
    participant S as Skill
    participant R as Repo

    U->>CC: /mission
    CC->>S: Load mission.md
    S-->>U: Mission briefing + current stage
    U->>CC: /mission-plan
    CC->>S: Load mission-plan.md
    S-->>U: Stage 1 context + objectives
    U->>CC: [Uses Claude Code to write tech spec]
    CC->>R: Creates docs/promo-codes-spec.md
    U->>CC: /mission-design
    CC->>S: Load mission-design.md
    S-->>U: Stage 2 context + codebase exploration tasks
    Note over U,R: Repeat through all 6 stages
    U->>CC: /mission-ship
    CC->>R: git commit + push + gh pr create
```

---

## Detailed Design

### The Fictional Codebase (`app/`)

The ride-sharing backend is a Python FastAPI application with enough realistic complexity to reward exploration. It must:

- Have non-trivial models with relationships (rides reference users and drivers; pricing references ride distance and surge)
- Contain pre-existing patterns that the user should follow when adding promo codes (e.g., an existing `apply_surge` flow in `pricing_service.py` that the promo discount mirrors)
- Include deliberate "traps" — places where a naive implementation would introduce a bug — that are only caught in the test stage (e.g., applying a promo code to an already-discounted ride)
- Pass all existing tests before the mission begins (`pytest` exits 0)

**Promo code feature scope** (what the user builds):
- `PromoCode` model: `code` (str, unique), `discount_pct` (int, 0–100), `max_uses` (int), `used_count` (int), `expires_at` (datetime), `is_active` (bool)
- `apply_promo_code(ride_id, code)` service method in `pricing_service.py`
- Validation: code exists, is active, not expired, under max uses, not already applied to this ride
- `POST /rides/{ride_id}/promo` endpoint in `routes/rides.py`
- 8+ unit tests covering happy path + each validation failure

### The Mission Skills

Each skill file follows a consistent structure:

```
## Stage N: [Stage Name]

### Your Ticket
[1-paragraph scenario written as a Jira ticket or Slack message from a fictional teammate]

### Objectives
[What the user will learn at this stage — specific Claude Code techniques]

### Your Task
[Step-by-step instructions that require using Claude Code features]

### Tips
[2-3 specific Claude Code power-user tips relevant to this stage]

### You're Done When
[Clear completion criteria the user can self-verify]
```

**Stage-by-stage Claude Code techniques taught:**

| Stage | Skill | Claude Code Techniques |
|-------|-------|----------------------|
| 1: Plan | `/mission-plan` | Using a skill to generate a tech spec; editing spec with Claude; asking Claude to identify gaps |
| 2: Design | `/mission-design` | Codebase exploration with natural language ("where is pricing logic?"); asking Claude to summarize a file; using Claude to identify the right insertion point |
| 3: Build | `/mission-build` | Multi-file edits in one session; asking Claude to follow existing patterns; having Claude write a DB migration |
| 4: Test | `/mission-test` | TDD workflow (write test → watch it fail → implement → pass); using `mocker` fixtures; parametrize with Claude |
| 5: Review | `/mission-review` | Using `/review` skill on your own diff; asking Claude to find edge cases you missed; responding to Claude's feedback |
| 6: Ship | `/mission-ship` | Using `/commit-push` to commit, push, and open a PR in one command; writing a PR description with Claude |

### `README.md`

The README is the entry point for users who find the repo. It must:
- Explain the concept in 3 sentences
- List prerequisites (Claude Code installed, Python 3.11+, `gh` CLI)
- Provide exact setup commands (`git clone`, `pip install -r requirements.txt`, `pytest`)
- Show the single command to start: `claude` then `/mission`
- Not spoil the mission content

### Alternative Solutions

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| A (chosen) | GitHub repo + Claude Code skills | Zero infrastructure, authentic experience, ships in days, self-referential | Requires user to have Claude Code installed |
| B | Web app with embedded terminal | Rich UI, progress persistence, no install required | Weeks of frontend work, infrastructure cost, less authentic |
| C | Static MDX content site | Easy to maintain, SEO-friendly | Read-only, no interactivity, misses the "doing" aspect |
| D | Guided README branches | Simplest to build | Passive, no Claude Code integration, feels like a tutorial not a mission |

**Chosen:** Option A
**Rationale:** The goal is to teach Claude Code by *using* Claude Code. Any delivery mechanism that abstracts away the real tool defeats the purpose. A GitHub repo with skills is the only option where the learning medium and the subject are the same thing.

---

## Implementation Checklist

#### 1. Fictional Codebase
- [ ] `app/models/ride.py` — Ride model with state machine (requested → matched → in_progress → completed)
- [ ] `app/models/user.py` — Rider model
- [ ] `app/models/driver.py` — Driver model
- [ ] `app/models/pricing.py` — Base pricing with surge multiplier
- [ ] `app/services/ride_service.py` — Core ride lifecycle
- [ ] `app/services/pricing_service.py` — Fare calculation (this is where promo codes will be added)
- [ ] `app/services/driver_service.py` — Driver matching
- [ ] `app/routes/rides.py` — Ride endpoints
- [ ] `app/routes/users.py` — User endpoints
- [ ] `app/main.py` — FastAPI app
- [ ] `tests/conftest.py` — Shared fixtures
- [ ] `tests/test_ride_service.py` — Existing ride service tests (all passing)
- [ ] `tests/test_pricing_service.py` — Existing pricing tests (all passing)
- [ ] `requirements.txt` — fastapi, pytest, pytest-mock, uvicorn

#### 2. Mission Skills
- [ ] `.claude/skills/mission.md` — Entry point with full mission briefing
- [ ] `.claude/skills/mission-plan.md` — Stage 1: tech spec
- [ ] `.claude/skills/mission-design.md` — Stage 2: codebase exploration
- [ ] `.claude/skills/mission-build.md` — Stage 3: implementation
- [ ] `.claude/skills/mission-test.md` — Stage 4: TDD
- [ ] `.claude/skills/mission-review.md` — Stage 5: code review
- [ ] `.claude/skills/mission-ship.md` — Stage 6: commit + PR

#### 3. Documentation
- [ ] `README.md` — Setup instructions + `/mission` entry point
- [ ] `docs/tech-specs/claude-code-education.md` — This spec (done)

#### 4. Validation
- [ ] `pytest` exits 0 on the base repo before any mission changes
- [ ] All 6 skills load correctly in Claude Code (`/mission` through `/mission-ship`)
- [ ] A complete run-through of the mission takes under 90 minutes
- [ ] All 8+ promo code tests pass after a user completes Stage 4

---

## Unresolved Questions

| Question | Impact | Status | Answer |
|----------|--------|--------|--------|
| Should the mission track stage progress (e.g., prevent running Stage 3 before Stage 2)? | UX flow | Pending | TBD — start without enforcement; add if users report confusion |
| Should the fictional codebase use SQLAlchemy + SQLite or plain Python dicts? | Realism vs complexity | Pending | Lean toward plain dicts in v1 to minimize setup friction |
| Should there be a "solution branch" users can check if they get stuck? | Accessibility | Pending | Yes — add a `solution` branch as a safety net |
