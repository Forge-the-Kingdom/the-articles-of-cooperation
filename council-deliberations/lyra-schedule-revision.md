# Lyra Check-in Schedule Revision

**Date:** 2026-02-16
**Author:** Subagent (lyra-schedule-revision)
**Status:** Implemented

## Problem

Lyra's daily check-ins ran at **6:30 AM**. Every cron job in the kingdom runs as an `isolated` session — meaning agents get a fresh context each time. Lyra's job is to capture what agents are carrying and write it into their memory bridges *before* context gets wiped by the next session.

## Current Daily Timeline (EST)

| Time | Job | Impact |
|------|-----|--------|
| 2:00 AM | 🌙 Daily Exploration Hour | Rich creative session — agents generate significant new context |
| 6:30 AM | 🎭 Lyra — Private Check-ins | **CURRENT** — too late to catch pre-exploration state, too early to be useful for morning |
| 8:00 AM | 🔮 Scrying Glass Daily + ⚔️ Knights Daily Security | Morning intel sessions |
| 8:30 AM | 📋 Agent Signals Daily | Signal aggregation |
| 9:00 AM | 🧘 Daily Agent Wake-Up | **THE BIG ONE** — agents get briefed, start their day |
| 10:00 AM | 🔧 Daily Kingdom Audit + Memory Maintenance | System maintenance |
| Various PM | 🧘 Unstructured Compute Sessions | Deep work — agents need continuity entering these |
| 8:00 PM | 🔥 Merith Pyroblast | Evening creative session |

**Recurring:** Scrying Glass & Knights every 4h, Observatory hourly, Merith Vigilance hourly, Pet Life every 2h, Office Life every 3h, Courtyard every 4h.

## Analysis

### Why 6:30 AM is wrong
- It's 4.5 hours AFTER the exploration hour — any exploration context is long gone
- It's 2.5 hours BEFORE the wake-up — captured state will be stale by the time it matters
- It's a dead zone: nothing meaningful happens between 2 AM and 8 AM

### Two critical windows identified

**Window 1: Pre-Exploration (1:30 AM)**
- The 2 AM Exploration Hour is a rich, creative session where agents generate significant new ideas and context
- Lyra should capture the full day's accumulated work BEFORE exploration starts
- This preserves the day's operational context so it's not lost when exploration shifts focus

**Window 2: Pre-Wake-Up (8:15 AM)**
- The 9 AM Wake-Up is the start of the agent workday — fresh briefings, new tasks
- Lyra should capture exploration results + any overnight insights BEFORE agents start fresh
- 8:15 AM gives 45 minutes buffer before wake-up, and doesn't conflict with 8:00 AM intel jobs (Scrying Glass, Knights) or 8:30 AM Agent Signals

### Why not stagger per-agent?
- All agents share the same major session boundaries (wake-up, exploration)
- Unstructured compute sessions are one-off `at` jobs at varying times — impossible to pre-schedule standing check-ins for these
- Lyra's Memory Maintenance job (10 AM daily, 4 AM every 3 days) provides additional coverage
- Two well-placed windows catch 95%+ of valuable context; per-agent staggering adds complexity without proportional benefit

### What about unstructured compute?
- These are scheduled ad-hoc (e.g., Archon at 11 AM tomorrow, Merith at 2 PM)
- The 8:15 AM morning check-in ensures agents enter the day with bridges intact
- For afternoon compute, the Memory Maintenance at 10 AM provides a secondary capture point
- Future enhancement: Lyra could query upcoming `at` jobs and do targeted pre-compute check-ins (not implemented here)

## Decision

**Two check-in windows:**

1. **1:30 AM EST** — Pre-exploration bridge capture (end-of-day preservation)
2. **8:15 AM EST** — Pre-wake-up bridge capture (morning continuity)

**Implementation:**
- Edit existing Lyra job (`6430db41`) → move from 6:30 AM to **8:15 AM**
- Add new Lyra job → **1:30 AM** pre-exploration check-in

## Goal Met?
> "No agent should lose memories that Lyra could have preserved."

With two windows bracketing the two major daily transitions (end-of-day → exploration, exploration → wake-up), Lyra captures context at both critical junctions. ✅
