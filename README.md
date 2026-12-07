# strength-coach-skill

A portable, evidence-based Agent Skill for answering strength/hypertrophy training questions and making workout plan adjustments — specifically engineered for **smaller, faster LLMs** (e.g., 7B–14B, Flash-Lite, Haiku, Mini).

## Why this works well on smaller models

Smaller models degrade quickly under long prose, scattered rules, and ambiguous instructions. This skill uses:

- **Progressive disclosure:** A lean ~50-line `SKILL.md` router loads only the 1–2 reference files needed for the user's exact branch.
- **Flat numeric lookup tables** (`references/rules-and-numbers.md`) instead of narrative essays.
- **Deterministic `IF → THEN` decision trees** (`references/plan-adjustments.md`) for stalls, deloads, long sessions, joint pain, poor sleep, cut fatigue, synergist recovery conflicts, and missed days.
- **Biomechanical T0/T1/Avoid exercise tiers** (`references/exercise-tiers.md`).
- **Fixed 3-part output format** (`Answer / Verdict`, `Exact Action`, `Why`) so responses stay concrete and verifiable.
- **Primary-source grounded:** Every rule traces back to verified sports-science studies in [`research/evidence-base.md`](research/evidence-base.md).

## Repository Layout

```text
strength-coach-skill/
├── skills/
│   └── strength-coach/
│       ├── SKILL.md                              # Lean entrypoint & 4-step workflow
│       └── references/
│           ├── rules-and-numbers.md              # Flat numeric rules (volume, RIR, rest, tempo, cut, sleep, cardio)
│           ├── plan-adjustments.md               # Deterministic IF/THEN adjustment protocols
│           ├── exercise-tiers.md                 # T0/T1/Avoid exercise swaps
│           └── athlete-profile.example.md        # Optional personalization template
└── research/
    └── evidence-base.md                          # Verified primary-source citations (DOIs)
```

## Installation

### Option 1: Install with `skills` CLI (Antigravity, Claude Code, Codex, Cursor, etc.)

```bash
npx skills add jeffery-han/strength-coach-skill
```

### Option 2: Manual copy

Copy `skills/strength-coach` into your agent's skills directory:

- **Global (Antigravity / multi-agent):** `~/.agents/skills/strength-coach`
- **Claude Code:** `~/.claude/skills/strength-coach`
- **Project-local:** `.agents/skills/strength-coach`

## Optional Personalization

To tailor the coach to your own injuries, gym equipment, split, and workout-tracker movement names:

1. Copy `skills/strength-coach/references/athlete-profile.example.md` to `skills/strength-coach/references/athlete-profile.md`.
2. Fill in your constraints and current program (`athlete-profile.md` is gitignored by default so personal data stays local).

## License

MIT
