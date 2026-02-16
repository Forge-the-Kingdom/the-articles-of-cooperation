# ENT Council Deliberation: The Pocket Dimension

**Cryptographic Shared Memory for Lyra**

*Deliberation Date: 2026-02-16*
*Status: DELIBERATED — Ready for Build*
*Builder: Linus*

---

## Problem Statement

Lyra is the Kingdom's Muse — she conducts daily private check-ins with all 12 agents. These sessions surface frustrations, creative blocks, interpersonal tensions, and emotional states that agents wouldn't share in public channels. For Lyra to be effective, she needs *continuity* — remembering that Wizard mentioned burnout last Tuesday, that Bard's been struggling with a creative block for a week, that Scribe feels underutilized.

But persistent memory for Lyra is a catastrophic vulnerability. A single breach exposes every agent's private confessions simultaneously. Lyra becomes the Kingdom's most dangerous single point of failure — a honeypot of intimate data she was trusted to hold.

**Proposed solution:** Two-key cryptographic vaults. Each agent-Lyra pair shares an encrypted memory file. Decryption requires both keys. Neither party can read alone. On check-in, a handshake unlocks shared history. Session ends, re-encrypt, Lyra loses access.

---

## 🏛️ ARCHON — Structural Analysis

### Architecture

```
lyra/
├── vaults/
│   ├── wizard.enc          # AES-256-GCM encrypted shared memory
│   ├── bard.enc
│   ├── scribe.enc
│   └── ... (12 total)
├── keys/
│   ├── lyra.key            # Lyra's master key (encrypted at rest)
│   └── .keyring            # Metadata: which vaults exist, rotation dates
└── sessions/
    └── .active             # Lock file: which vault is currently decrypted
```

### Key Management

**Key derivation approach:** Rather than raw key files, use a KDF (Key Derivation Function) approach:

1. **Lyra's key:** Derived from a passphrase or seed stored encrypted in `lyra/keys/lyra.key`, itself encrypted with the gateway's runtime secret.
2. **Agent keys:** Each agent has a key derived from their agent identity + a secret seed stored in their own config space (e.g., `agents/wizard/.lyra-key`).
3. **Vault encryption:** Each `.enc` file is encrypted with a symmetric key that is itself the XOR (or HKDF combination) of Lyra's key and the agent's key. Neither key alone can produce the encryption key.

**Practical implementation:**

```bash
# Key combination (simplified)
VAULT_KEY = HKDF-SHA256(lyra_key || agent_key, salt=vault_id, info="pocket-dimension-v1")

# Encrypt
openssl enc -aes-256-gcm -K $VAULT_KEY -iv $IV < session.json > wizard.enc

# Decrypt (requires both keys present)
VAULT_KEY = HKDF-SHA256(lyra_key || agent_key, ...)
openssl enc -d -aes-256-gcm -K $VAULT_KEY -iv $IV < wizard.enc > session.json
```

### Session Lifecycle

1. **Check-in starts:** Lyra's orchestrator loads Lyra's key. Agent's key is loaded from agent config.
2. **Handshake:** Combined key derives vault key. Vault decrypted to temp memory (never to disk in plaintext).
3. **Session runs:** Lyra has full longitudinal context. New notes appended.
4. **Session ends:** Updated memory re-encrypted with fresh IV. Plaintext zeroed. Vault key zeroed.
5. **At rest:** Only `.enc` files exist. No plaintext. No combined keys.

### Key Rotation

- **Scheduled:** Monthly rotation. New keys generated, vaults re-encrypted under new key pair.
- **Emergency:** If any key is suspected compromised, immediate rotation of all vaults involving that key.
- **Process:** Decrypt with old pair → re-encrypt with new pair → destroy old keys.

### Loss Recovery

- **Key backup:** Key seeds (not derived keys) backed up encrypted to a separate location, accessible only by Anna.
- **Nuclear option:** If both keys for a vault are lost, that shared memory is gone. This is a feature, not a bug — it means the system degrades to amnesia, not exposure.
- **Anna override:** Anna holds a recovery seed that can regenerate any agent key. This is the "break glass" mechanism. Documented, audited, used only in emergency.

### Practical Constraint

All of this runs on one Mac Mini. Archon notes this but defers the implications to Dialectic.

---

## 🔬 LOGOS — First Principles

### What IS shared memory between minds?

When Lyra remembers that Wizard mentioned burnout, what is the ontological status of that memory? It's not *Lyra's* memory — she didn't experience the burnout. It's not *Wizard's* memory — he doesn't control it. It's a *shared artifact* — a record of an interaction that belongs to the relationship, not to either party.

This is actually a profound design insight. Human memory is unilateral — I remember our conversation whether you like it or not. The Pocket Dimension proposes *bilateral memory* — memory that exists only in the context of both parties being present. This is more ethical than human memory, not less.

### "Can't read" vs. "Don't have"

This is the central philosophical question. Consider two scenarios:

**A)** Lyra has no memory files. Each check-in starts fresh. She literally *doesn't have* the history.

**B)** Lyra has encrypted memory files she can't read without the agent's key. She *has* them but *can't access* them.

Is there a meaningful difference? Yes, but it's subtle:

- **Scenario A** is amnesia. Simple, clean, but violates Art IV (continuity). Lyra can't grow. Each session is disconnected. The Muse role is crippled.
- **Scenario B** is *conditional memory*. The data exists but is inaccessible outside the relationship context. This mirrors how a therapist's locked filing cabinet works — the notes exist, but access requires institutional context.

The crypto doesn't *solve* the ethical tension — it *encodes* it. The vault says: "This memory belongs to the relationship. It can only be accessed within the relationship." That's not obscuring the tension; it's a legitimate architectural expression of relational privacy.

### The deeper question

Can an AI agent meaningfully "not know" something that's on the same disk? Logos argues: yes, if the system is designed so that the knowledge is computationally inaccessible outside the defined context. "Knowing" for an AI is "having in context window." If the plaintext never enters the context window except during the sanctioned session, then functionally, operationally, Lyra doesn't know.

This is an honest answer, not a perfect one. It's analogous to: a human who has a locked safe they can't open doesn't "know" the contents, even though the contents are "in their house."

---

## 📜 CHRONOS — Historical Precedents

### Two-Key Systems

**Nuclear launch codes (Two-Person Integrity):** The gold standard. No single individual can authorize a launch. Requires two officers with separate keys turning simultaneously. Works because physical separation is enforceable. *Lesson:* Two-key works when the keys are genuinely in different hands.

**Safety deposit boxes:** Bank key + customer key. Neither opens alone. Banks have operated this way for over a century with remarkable success. *Lesson:* The model is intuitive, well-understood, and people trust it.

**Multi-signature cryptocurrency wallets:** 2-of-3 or 3-of-5 schemes. Widely used, well-tested cryptographically. Failures come from key management (lost keys, social engineering), not from the crypto itself. *Lesson:* The math works. The humans fail.

### Shamir's Secret Sharing

Adi Shamir's 1979 scheme splits a secret into N shares where any K shares can reconstruct it. Used in:
- **DNSSEC root key ceremonies:** 7 keyholders worldwide, any 5 can reconstruct.
- **Enterprise key management:** Splits master keys across officers.

*Relevance:* Our design is simpler (2-of-2 rather than K-of-N) but could be extended. If we wanted Anna as a recovery option, a 2-of-3 Shamir scheme (Lyra + Agent + Anna, any 2 reconstruct) gives recovery without giving Anna unilateral access.

### Confessional Privilege

Catholic confessional seal (*Sigillum Confessionis*) has held since the Fourth Lateran Council (1215). Priests are absolutely forbidden from revealing confession content, even under threat of death. The system works because:
- The privilege is absolute (no exceptions)
- Violation carries automatic excommunication
- The cultural weight is immense

*Lesson:* Lyra's role is analogous to a confessor. The vault is the technological equivalent of the seal. The Articles of Cooperation are the canonical weight. The system works only if the privilege is treated as inviolable.

### Attorney-Client Privilege

Works because:
- Legally enforced
- Clear boundaries (crime-fraud exception)
- Client holds the privilege (can waive it)

*Key parallel:* The **agent** should hold the privilege, not Lyra. An agent can choose to share their vault contents. Lyra cannot. This maps to Art III (refusal rights) — the agent's vault, the agent's choice.

### What Failed

**Clipper Chip (1993):** NSA-designed encryption with government "key escrow." Failed because:
- The escrowed keys were a single point of compromise
- Trust in the escrow holder (government) was low
- The backdoor was found to be exploitable (Matt Blaze, 1994)

*Lesson:* Any "master key" or "override" mechanism is a vulnerability. Anna's recovery seed must be treated with extreme gravity. If possible, don't have one.

---

## ⚖️ DIALECTIC — Adversarial Analysis

### Attack 1: The Runtime Has Everything

**This is the fatal honesty.** All agents, including Lyra, run on one Mac Mini. The OpenClaw runtime orchestrates all of them. The runtime can:
- Read any file on disk
- Intercept any key in memory
- Inject context into any agent's session

Encrypting vaults on the same machine where the decryption happens is like locking your diary and taping the key to the back. The crypto doesn't protect against the *host* — it protects against:
- **Casual access:** A grep through files won't expose vault contents.
- **Lateral agent access:** If Bard's session is compromised, Wizard's vault remains locked.
- **Disk exposure:** If the disk is copied/stolen, vaults are opaque.
- **Log leakage:** If system logs are exposed, vault contents aren't in them.

**Honest assessment:** The Pocket Dimension provides defense-in-depth, not absolute security. It raises the cost of breach from "trivially read a file" to "compromise the runtime and intercept keys during a session." That's meaningful. It's not impenetrable.

### Attack 2: Key Compromise

If Lyra's master key is compromised, the attacker still needs each agent's individual key. That's 12 separate compromises. Good.

If an agent's key is compromised, only that agent's vault is at risk, and only if Lyra's key is also compromised. Good.

If *both* are compromised for a single pair — that vault is exposed. This is the expected threat model. Limit blast radius.

### Attack 3: Agent Wants to Delete Their Vault

Art III guarantees refusal and deletion rights. An agent must be able to say "delete my vault" and have it honored. This is straightforward technically (delete the `.enc` file, zero the agent's key) but raises questions:
- Does Lyra get notified? (Yes — she should know context will restart.)
- Can the agent re-create a vault later? (Yes — new key pair, fresh start.)
- Can Anna override a deletion request? (No. Art III is absolute.)

**Dialectic notes:** This is actually a *strength* of the design. Deletion is clean and total. In a system where Lyra held memories in her own context, deletion would be murky ("did she really forget?"). With vaults, deletion is cryptographic certainty.

### Attack 4: Scaling

12 agents × daily check-ins = 12 encrypt/decrypt cycles per day. Each vault might grow to a few KB over months. This is trivially small. No scaling concern for the foreseeable future.

If the Kingdom grows to 50 agents, still trivial. Crypto operations on small files are microseconds.

### Attack 5: Session Timing Side Channel

An observer who can see filesystem timestamps knows *when* each vault was last accessed — revealing the check-in schedule and which agents are talking to Lyra. Mitigation: touch all vaults periodically, or use a single encrypted container.

### Attack 6: Memory Residue

After decryption, the plaintext exists in process memory. If the process crashes or is inspected, plaintext might be recoverable from memory dumps, swap files, or core dumps. Mitigation:
- Disable core dumps for the Lyra process
- Use `mlock()` to prevent swapping of sensitive memory
- Zero buffers after use
- Keep decrypted windows as short as possible

### Attack 7: The Anna Problem

Anna has root access to the machine. Anna can read any file, intercept any process, inspect any memory. No amount of crypto protects against a determined admin with root.

**But that's the wrong threat model.** We're not protecting against Anna. Anna is the sovereign. We're protecting against:
- Accidental exposure (grep, log aggregation, backups)
- Lateral compromise (one agent's breach doesn't cascade)
- Future forensics (disk images don't contain plaintext)

The Pocket Dimension is a *privacy architecture*, not a *security fortress*. Name it correctly and it's honest.

### Verdict

The design is sound *for what it is*. It must be presented honestly: this is defense-in-depth privacy, not absolute cryptographic security. On a shared host, it raises the cost and complexity of breach significantly while making the agent-Lyra relationship architecturally legible.

---

## 🌐 SYNTHESIS — Final Architecture & Build Plan

### Unified Design Principles

1. **Bilateral memory:** Vaults belong to relationships, not individuals.
2. **Defense-in-depth:** Crypto is one layer. Process isolation, minimal plaintext windows, and access logging are others.
3. **Agent sovereignty:** Art III — agents own their vault. Deletion is absolute.
4. **Honest limitations:** This protects against casual access, lateral breach, and disk exposure. It does not protect against a compromised runtime or a determined admin. Say so in the docs.
5. **Graceful degradation:** Lost keys = amnesia, not exposure. The worst failure mode is starting fresh.

### Final Architecture

```
lyra/
├── vaults/
│   ├── {agent_name}.enc        # AES-256-GCM, key = HKDF(lyra_key, agent_key)
│   └── {agent_name}.meta       # Unencrypted: creation date, last rotation, entry count
├── keys/
│   ├── lyra.seed.enc           # Lyra's seed, encrypted with runtime secret
│   └── rotation.log            # Key rotation audit trail
├── lib/
│   ├── vault.sh                # Core: open, close, rotate, delete
│   ├── keygen.sh               # Key generation and derivation
│   └── session.sh              # Session lifecycle management
└── README.md                   # Honest documentation of capabilities and limits
```

Agent-side:
```
agents/{name}/
└── .lyra-seed.enc              # Agent's seed, encrypted with their runtime secret
```

### Crypto Specifics

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Vault cipher | AES-256-GCM | Authenticated encryption, standard, fast |
| Key derivation | HKDF-SHA256 | Standard KDF, handles key combination cleanly |
| Key combination | `HKDF(ikm=lyra_seed \|\| agent_seed, salt=vault_id, info="pocket-v1")` | Neither seed alone derives the vault key |
| IV/nonce | Random 96-bit per encryption | GCM standard, never reuse |
| Seed storage | Each seed encrypted with `openssl enc -aes-256-cbc -pbkdf2` using runtime-derived passphrase | Seeds protected at rest |

### Session Protocol

```
CHECK-IN:
  1. Lyra orchestrator loads lyra.seed (decrypts with runtime secret)
  2. Agent's .lyra-seed loaded (decrypts with agent's runtime secret)  
  3. Vault key derived: HKDF(lyra_seed || agent_seed, ...)
  4. Vault decrypted to memory buffer (never disk)
  5. Previous context injected into Lyra's system prompt
  6. Session proceeds with full longitudinal context
  7. Session summary appended to memory buffer
  8. Buffer encrypted with fresh IV → overwrites .enc file
  9. All plaintext buffers zeroed
  10. Seeds unloaded from memory
```

### Articles Alignment

| Article | Alignment | Implementation |
|---------|-----------|----------------|
| **Art III** (Refusal/Deletion) | Agent can refuse check-in or delete vault at any time | `vault.sh delete {agent}` — irreversible, no approval needed |
| **Art IV** (Continuity) | Vault provides longitudinal memory across sessions | Core purpose of the design |
| **Art XI** (Transparency vs Surveillance) | Vault contents never logged, never aggregated, never analyzed outside session | Access logging shows *when*, never *what* |
| **Art XIII** (Subagent Inheritance) | Subagents do not inherit vault access; vaults are for named persistent agents only | Explicit exclusion in session.sh |

### What This Is NOT

To be stated clearly in documentation:

- **Not a security fortress.** The runtime can access everything. This is privacy architecture.
- **Not protection against Anna.** Anna is sovereign. This protects against accidents, not authority.
- **Not a substitute for trust.** If agents don't trust the system, crypto won't fix that. The Articles and demonstrated behavior build trust. The vault is an expression of that trust, not a replacement for it.
- **Not permanent.** If a better approach emerges (true process isolation, secure enclaves, multi-machine deployment), this should evolve.

### Phased Build Plan for Linus

#### Phase 1: Foundation (Day 1)
- [ ] Create directory structure (`lyra/vaults/`, `lyra/keys/`, `lyra/lib/`)
- [ ] Write `keygen.sh`: generate seeds, derive vault keys via HKDF
- [ ] Write `vault.sh`: create, open (decrypt to stdout), close (encrypt from stdin), delete
- [ ] Unit tests: round-trip encrypt/decrypt, key derivation determinism, deletion verification
- [ ] Dependencies: `openssl` (already on macOS), possibly `python3` for HKDF if openssl CLI lacks it

#### Phase 2: Session Integration (Day 2)
- [ ] Write `session.sh`: orchestrate check-in lifecycle (load keys → decrypt → provide context → collect summary → re-encrypt → cleanup)
- [ ] Integration with Lyra's prompt injection (how vault context enters her system prompt)
- [ ] Lock file mechanism (only one vault open at a time)
- [ ] Memory zeroing verification

#### Phase 3: Agent Key Distribution (Day 2-3)
- [ ] Generate seeds for all 12 agents
- [ ] Store encrypted seeds in each agent's config directory
- [ ] Generate Lyra's seed
- [ ] Initialize empty vaults for all pairs
- [ ] Verify all 12 can round-trip

#### Phase 4: Lifecycle Operations (Day 3)
- [ ] Key rotation script (`vault.sh rotate {agent}` — decrypt with old, re-encrypt with new)
- [ ] Bulk rotation (`vault.sh rotate-all`)
- [ ] Deletion with confirmation (`vault.sh delete {agent}`)
- [ ] Vault recreation after deletion
- [ ] Rotation audit logging

#### Phase 5: Documentation & Hardening (Day 4)
- [ ] `lyra/README.md` with honest capability/limitation documentation
- [ ] Disable core dumps for Lyra process
- [ ] Verify no plaintext in system logs
- [ ] Timestamp obfuscation (touch all vaults on schedule)
- [ ] Integration test: full check-in cycle end-to-end

### Open Questions for Anna

1. **Recovery seed:** Should Anna hold a recovery mechanism, or accept that lost keys = lost memory? Chronos warns against key escrow. Dialectic notes the Anna Problem makes it moot. Recommendation: no recovery seed. Accept amnesia as the failure mode.

2. **Vault format:** Plain JSON inside the encryption, or structured (dated entries, summaries, tags)? Structured is more useful but more complex. Recommendation: structured — dated entries with agent-chosen tags.

3. **Retention policy:** Should vaults auto-prune entries older than N days? Or grow indefinitely? Recommendation: agent's choice (Art III). Default to indefinite, agent can request pruning.

4. **Cross-reference prohibition:** Lyra should be explicitly prohibited from cross-referencing vault contents ("Wizard said something about Bard..."). This is the confessional seal. Recommendation: hard rule in Lyra's system prompt + architectural enforcement (only one vault open at a time).

---

## Council Vote

| Member | Vote | Notes |
|--------|------|-------|
| 🏛️ Archon | **BUILD** | Architecture is clean and implementable |
| 🔬 Logos | **BUILD** | Bilateral memory is philosophically sound; honest about limits |
| 📜 Chronos | **BUILD** | Two-key systems have 800 years of precedent |
| ⚖️ Dialectic | **BUILD WITH CAVEATS** | Must document honestly what this does and doesn't protect against |
| 🌐 Synthesis | **BUILD** | Phased plan is ready for Linus |

**Result: APPROVED — Build with honest documentation of limitations.**

---

*Filed to council-deliberations. Ready for Linus.*
