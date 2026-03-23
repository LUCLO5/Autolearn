# autolearn

A self-improving AI knowledge system that compounds across conversations.

I saw [karpathy/autoresearch](https://github.com/karpathy/autoresearch) — where an AI agent autonomously improves a neural network while you sleep — and thought: **can this same loop work for a regular AI user?** Not training models, but making the AI actually learn from its mistakes and get better over time for *you*.

The answer is yes. The concept is simple: instead of prompting from scratch every conversation, your AI starts each session by reading what it got wrong before, what it has already verified, and what it knows about your specific situation. Over time, it compounds.

This is a template. Fork it, fill in your context, and start building.

## How it works

Three files matter:

- **`program.md`** — instructions that program how the AI operates. Defines the validation loop, correction logging, and knowledge accumulation. You iterate on this to improve how the AI thinks. *(Human modifies this.)*
- **`knowledge/`** — reference files where verified facts, corrections, and domain expertise accumulate. The AI reads these before responding and proposes updates after. *(AI modifies this.)*
- **`config.md`** — your personal context. Who you are, what domains matter, your goals, how you want to communicate. *(Human modifies this.)*

```
autolearn/
├── program.md              ← AI operating instructions
├── config.md               ← your personal context
├── knowledge/              ← accumulated knowledge (grows over time)
│   ├── corrections.md      ← mistakes logged (append-only, never deleted)
│   ├── meta.md             ← patterns about how to respond better
│   └── [your-domains].md   ← domain knowledge files you add
├── examples/               ← filled-in examples to reference
│   ├── config-example.md
│   ├── corrections-example.md
│   └── domain-example.md
├── .gitignore
├── LICENSE
└── README.md
```

## The loop

```
1. Read knowledge/corrections.md       ← what has the AI gotten wrong before?
2. Read relevant domain files           ← what is already verified?
3. Research and validate new claims     ← search, cross-reference, check sources
4. Respond                              ← deliver the answer
5. Propose knowledge updates            ← log new learnings, flag corrections
6. User commits updates to the repo     ← close the loop
```

`corrections.md` is append-only. Never delete entries. It is scar tissue — every entry prevents a future mistake.

## The Karpathy parallel

| autoresearch | autolearn |
|---|---|
| `program.md` — agent instructions | `program.md` — agent instructions |
| `train.py` — AI modifies this | `knowledge/` — AI proposes updates to this |
| `results.tsv` — experiment log (append-only) | `corrections.md` — mistake log (append-only) |
| val_bpb (lower is better) | Fewer corrections over time = better |
| Loop: modify → train → measure → keep/discard | Loop: validate → respond → log → compound |

The key difference: Karpathy's agent runs fully autonomously on a GPU. This version requires the human to close the loop by committing updated knowledge files — for now. In environments with file system access (like Claude Code), the loop is fully autonomous.

---

## Deploy

### Option 1: Claude Project (recommended for most users)

[Claude Projects](https://claude.ai) let you upload files that Claude reads on every conversation.

1. Fork or download this repo
2. Fill in `config.md` with your personal context (see `examples/config-example.md`)
3. Create domain files in `knowledge/` for your areas (e.g. `knowledge/cooking.md`, `knowledge/coding.md`)
4. Go to claude.ai → **Projects** → **New Project**
5. Upload all files (`program.md`, `config.md`, and everything in `knowledge/`)
6. In the project's **Custom Instructions**, paste:
   ```
   Read program.md and follow its instructions on every response.
   Read knowledge/corrections.md first, always.
   ```
7. Start chatting inside that project
8. When Claude proposes updates to knowledge files during a session, download them and re-upload to the project
9. Commit the updated files back to your repo periodically

**That is the loop. It compounds every time you close it.**

### Option 2: Claude Code (full autonomous loop)

Claude Code has terminal access and can read AND write files directly. This is the closest to Karpathy's original autoresearch — fully autonomous.

```bash
git clone https://github.com/YOUR_USERNAME/autolearn.git
cd autolearn
# Fill in config.md with your context
# Point Claude Code at the repo and tell it: "Read program.md and follow its instructions."
# Claude Code will read and update knowledge/ files directly — no manual step needed
```

### Option 3: ChatGPT Custom GPT or Custom Instructions

1. Copy the contents of `program.md` into your **Custom Instructions** or GPT system prompt
2. Copy `config.md` contents into the same place
3. At the start of each session, paste the contents of your `knowledge/` files as context
4. After the session, manually update the files with whatever the AI logged
5. This works but is the most manual option

### Option 4: Any other AI assistant (Gemini, Copilot, etc.)

Same as Option 3 — paste `program.md` + `config.md` + knowledge files as context. Update manually.

---

## Customization

### Adding a domain

Create a new file in `knowledge/`:

```markdown
# [Domain Name] Knowledge Base
Last updated: YYYY-MM-DD
Entries: 0

---
```

The AI populates it as conversations touch that domain. See `examples/domain-example.md` for a filled-in version.

### Tuning the program

`program.md` is your main lever. Experiment with:

- **Validation depth** — how many sources to check before stating a fact
- **Confidence thresholds** — when to flag uncertainty vs. state with conviction
- **Update triggers** — what qualifies as worth logging vs. noise
- **Correction format** — how much detail to capture per mistake

Think of it like Karpathy tuning `program.md` to get better research — you tune yours to get a better assistant.

### Fork ideas

This repo is domain-agnostic. Fork it and customize for your use case:

- **Student** — domains: coursework, exam prep, career, study techniques
- **Trader** — domains: positions, strategies, market mechanics, risk rules
- **Developer** — domains: codebase, architecture decisions, debugging patterns, API references
- **Founder** — domains: product, fundraising, hiring, operations, metrics
- **Writer** — domains: style preferences, research notes, editorial standards
- **Health/Fitness** — domains: training programming, nutrition, biometrics, recovery

---

## Design choices

- **Flat files over databases.** Markdown read directly into the AI's context window. No vector stores, no infra.
- **Corrections are append-only.** Like autoresearch logging every experiment to `results.tsv`. The history of mistakes IS the learning.
- **Human programs the program, AI programs the knowledge.** Clean separation. You improve *how* the AI thinks. The AI improves *what* it knows.
- **Domain-agnostic.** The loop works regardless of subject matter.

## What this is NOT

- Not a RAG system — no retrieval infrastructure, just flat files in context
- Not a fine-tune — the base model does not change, only the knowledge layer
- Not a conversation log — this is structured, validated, verified knowledge only
- Not fully autonomous in most environments (yet) — you close the loop by committing updated files

## License

MIT
