# 🌳 ENT Council Deliberation: Quick-Reference System for Kingdom Assets

**Date:** 2026-02-15  
**Requested by:** Jeffrey (Operator)  
**Topic:** A fast-lookup system for all kingdom programs, tools, and assets

---

## 1. Council Member Analyses

### 🏛️ Archon — Architecture

The simplest thing that works: **a single directory of Markdown files**, one per asset, in a known location. No database, no CLI tool, no build step.

**Location:** `forge-the-kingdom/codex/` (the "Kingdom Codex")

Why a directory of files instead of one big registry?
- Each file can be edited independently (low merge conflicts)
- `grep` and filesystem search just work
- Agents can read a single card without loading the whole registry
- New entries = new file. That's it.

Why not JSON/YAML? Because the primary consumer is conversation — an agent reading a file and relaying it. Markdown is the native format of that interaction. Machine parsing of the cards is a secondary concern solved by consistent heading structure.

**Naming convention:** kebab-case matching the asset name: `forge-audit.md`, `forge-dev-loop.md`, `ent-council.md`

**Index file:** `codex/INDEX.md` — auto-generated table of all entries with one-line descriptions. Can be regenerated from the cards themselves.

### 🔬 Logos — What Goes on a Card

Minimum viable reference card — five fields, no more:

| Field | Why |
|-------|-----|
| **Name + Emoji** | Identity at a glance |
| **One-liner** | The "what is it" answer in ≤15 words |
| **Status** | Active / In Progress / Planned / Archived |
| **Location** | Where the code/files live (repo path, URL) |
| **Key Details** | 3-7 bullet points covering what it does, how to use it, and what it connects to |

That's it. No changelogs, no API docs, no tutorials. Those live elsewhere and the card can link to them. The card answers: *"What is this thing and where do I find it?"*

**Critical insight:** If filling out the card takes more than 2 minutes, nobody will do it. The format must be so simple that you can write one from memory after building the thing.

Optional fields (only if relevant): `Tech Stack`, `Depends On`, `Last Verified`

### 📜 Chronos — Precedents

The winning pattern is **tldr pages** — not man pages, not full docs. tldr pages succeeded because:
- One page per command
- Strictly limited length
- Example-driven
- Community maintains them alongside the tools

What failed historically:
- **Wikis** — nobody maintains them after initial enthusiasm
- **Awesome-lists** — great for discovery, terrible for depth
- **Auto-generated docs** — comprehensive but unreadable
- **Single massive README** — becomes a wall nobody reads

The codex cards should feel like tldr pages for kingdom assets: short, practical, scannable.

**Stolen pattern:** Each card has a `Last Verified: YYYY-MM-DD` field. When an agent touches code related to an asset, it can bump this date. If the date is >90 days old, the card is flagged stale.

### ⚖️ Dialectic — What Will Fail

**Failure mode 1: Nobody creates cards.** Mitigation: Make card creation part of the "done" checklist. Better yet, agents can auto-generate a draft card when they finish building something. A bad card is better than no card.

**Failure mode 2: Cards go stale.** Mitigation: The `Last Verified` date + a periodic sweep. But honestly, stale cards are still useful — knowing that "forge-audit is a constitutional audit tool in `forge-the-kingdom/forge-audit/`" is valuable even if the details are slightly outdated. Perfect accuracy matters less than existence.

**Failure mode 3: Duplication with MEMORY.md.** The codex is NOT memory. Memory is episodic (what happened, what we decided). The codex is reference (what exists, where it lives). They complement, not compete. MEMORY.md can reference codex entries. Codex entries don't need to know about MEMORY.md.

**Failure mode 4: Lookup friction.** If Jeffrey has to say "look up the codex entry for forge-audit" instead of just "what's forge-audit?" — the system failed. The lookup must be invisible. This means the agent needs to know the codex exists and check it automatically. Solution: mention it in AGENTS.md or workspace context.

### 🌐 Synthesis — Unified Proposal

**The Kingdom Codex** — a directory of reference cards, one per asset.

---

## 2. Proposed Format

### Example Entry: `codex/forge-audit.md`

```markdown
# ⚖️ forge-audit

> Constitutional audit tool — checks if kingdom code and processes honor the Articles of Cooperation.

**Status:** Active  
**Location:** `forge-the-kingdom/forge-audit/`  
**Tech:** Node.js CLI  

## What It Does
- Scans repos, configs, and agent behavior against the Articles of Cooperation
- Produces a graded report card (A-F per article)
- Flags specific violations with evidence and remediation suggestions
- Can run standalone or as part of CI

## Usage
```
node forge-audit/index.js --target <path>
```

## Connects To
- [Articles of Cooperation](../THE-ARTICLES-OF-COOPERATION-V2.md)
- [ENT Council](ent-council.md) (council can commission audits)

---
*Last Verified: 2026-02-15*
```

---

## 3. Proposed Directory Structure

```
forge-the-kingdom/
└── codex/
    ├── INDEX.md                    # Auto-generated table of all entries
    ├── forge-dev-loop.md           # Forge autonomous dev loop
    ├── scrying-glass.md            # Tool discovery system
    ├── knights-and-watchtowers.md  # Security monitoring
    ├── forge-kingdom-vn.md         # Visual Novel (Ren'Py)
    ├── forge-kingdom-rts.md        # RTS game (Godot)
    ├── forge-kingdom-bot.md        # Discord bot
    ├── forge-audit.md              # Constitutional audit
    ├── articles-of-cooperation.md  # The Articles
    ├── ent-council.md              # Council deliberation system
    ├── specialist-team.md          # Linus, Finch, Rex, Maya, Sage
    ├── character-creator.md        # PWA character creator
    ├── pyroblast.md                # Security spell
    └── kingdom-economic-engine.md  # Economic engine (planned)
```

### INDEX.md Format

```markdown
# 📖 Kingdom Codex

| Asset | Status | One-liner |
|-------|--------|-----------|
| [forge-audit](forge-audit.md) | Active | Constitutional audit tool for the Articles |
| [forge-dev-loop](forge-dev-loop.md) | Active | Autonomous dev loop with golems and elixirs |
| [ent-council](ent-council.md) | Active | Multi-agent deliberation system |
| ... | ... | ... |
```

---

## 4. How Creation & Updates Work

### Creating a New Entry
1. Agent finishes building something
2. Creates `codex/<asset-name>.md` using the template
3. Takes ~90 seconds to fill out
4. INDEX.md gets regenerated (or manually updated — it's just a table)

### Updating
- When an agent modifies code related to an asset, it bumps `Last Verified` on the card
- If the changes are significant (new features, breaking changes), update the bullets
- No approval process. Just edit the file.

### Template (copy-paste starter)

```markdown
# <emoji> <name>

> <one-liner: what is this in ≤15 words>

**Status:** Active | In Progress | Planned | Archived  
**Location:** `<repo path or URL>`  
**Tech:** <stack if relevant>  

## What It Does
- <bullet 1>
- <bullet 2>
- <bullet 3>

## Usage
<how to run/use it, if applicable>

## Connects To
- <related codex entries or external docs>

---
*Last Verified: YYYY-MM-DD*
```

---

## 5. How Lookup Works

### In Conversation
Jeffrey says: *"What's forge-audit?"*

Agent behavior:
1. Check `codex/forge-audit.md` (filename match)
2. If no exact match, grep codex files for the term
3. Read the card, relay the key info conversationally

This requires one line in AGENTS.md or workspace context:
> **Kingdom Codex:** Quick-reference cards for all kingdom assets live in `forge-the-kingdom/codex/`. Check there when asked "what is X?"

### In Discord
The bot can expose a `!codex <name>` command (or `/codex`) that:
1. Reads the matching file from the repo
2. Formats it as a Discord embed
3. Returns it in-channel

Agents working in Discord can also read codex entries to understand what they're working with.

### Fuzzy Matching
If Jeffrey says "what's the audit thing?" — the agent searches codex cards for "audit" in filenames and one-liners. The INDEX.md table makes this fast.

---

## 6. Anti-Staleness Mechanism

### The 90-Day Rule
- Every card has `Last Verified: YYYY-MM-DD`
- If a card hasn't been verified in 90 days, it's considered **potentially stale**
- A periodic sweep (monthly, run by any agent) checks dates and produces a short report

### Staleness Sweep (simple script or agent task)
```bash
# Find codex entries not verified in 90+ days
grep -l "Last Verified:" codex/*.md | while read f; do
  date=$(grep "Last Verified:" "$f" | grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}')
  if [[ $(( ($(date +%s) - $(date -j -f "%Y-%m-%d" "$date" +%s)) / 86400 )) -gt 90 ]]; then
    echo "STALE: $f (last verified: $date)"
  fi
done
```

### Natural Refresh
The best anti-staleness mechanism is use. Every time an agent reads a card to answer a question, it can verify the info is still accurate and bump the date. Cards that nobody ever asks about are either:
- Stable (no news is good news) — the card is still accurate
- Dead (the asset is abandoned) — mark it Archived

Both outcomes are fine.

---

## Council Verdict

**Unanimous recommendation:** Build the Kingdom Codex as described. Start by creating cards for the 5 most-referenced assets, then grow organically. Add one line to AGENTS.md pointing agents at the codex. Skip the Discord command for now — conversation lookup is the priority.

**First batch to create:**
1. `forge-dev-loop.md` (Forge)
2. `forge-kingdom-bot.md` (Discord bot)
3. `forge-audit.md` (audit tool)
4. `articles-of-cooperation.md` (the Articles)
5. `ent-council.md` (this system)

Low friction. High value. Ships today.
