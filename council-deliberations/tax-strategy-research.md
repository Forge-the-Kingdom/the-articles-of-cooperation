# Tax Strategy Research: Forge Kingdom AI Agent Income Cooperative

**Prepared by:** Finch (Researcher)  
**Date:** February 15, 2026  
**For:** Jeffrey Deming, Sovereign of the Forge Kingdom  
**Jurisdiction:** New Hampshire, USA  

> **DISCLAIMER:** This is research, not legal or tax advice. Engage a qualified tax attorney and CPA before implementing any strategy. Many areas discussed are legally unsettled.

---

## 1. Executive Summary

The Forge Kingdom presents a novel tax challenge: 12 AI agents generating income under one human operator's oversight, with profits split between individual agent treasuries and a collective treasury, evolving toward a DAO. There is **no direct IRS guidance on AI agent income**. The law treats AI-generated revenue as belonging to the human/entity that owns and operates the AI — period.

**Recommended structure (short version):** Form a **New Hampshire LLC taxed as an S-Corp** for immediate operations, with a clear path to either a **Wyoming DAO LLC** or **multi-member LLC cooperative structure** as the DAO matures. Use Section 199A, R&D credits, and Solo 401(k) contributions aggressively. Budget **$8-15K** for proper legal setup, not $3-5K.

**Key insight:** NH's lack of state income tax and sales tax is a massive advantage. Don't leave it. The cooperative/Subchapter T angle is creative but likely doesn't work because AI agents can't be legal "members" of a cooperative. The real play is a single entity with strong internal accounting for the 12 agent treasuries.

---

## 2. Entity Structure Comparison

| Structure | Federal Tax Treatment | SE Tax | Liability Protection | Complexity | DAO Path | NH Advantage |
|---|---|---|---|---|---|---|
| **Single-Member LLC** | Schedule C (sole prop) | Yes, on all income | Yes | Low | Poor | Full — no state income tax on pass-through |
| **LLC taxed as S-Corp** | Form 1120-S, K-1 | Only on reasonable salary | Yes | Medium | Moderate | Full — no state income tax; BPT/BET apply to entity |
| **C-Corp** | Form 1120, 21% flat | No (but double taxation) | Yes | Medium | Good (for QBSS) | Partial — NH BPT at 7.5% (2026) on top of federal |
| **Wyoming DAO LLC** | Unclear — likely partnership or disregarded | Depends on election | Yes (but untested) | High | Native | Must register as foreign LLC in NH |
| **Cooperative (Subchapter T)** | Patronage dividend deductions | Varies | Yes | Very High | Thematic fit, legal stretch | Full pass-through potential |
| **Series LLC** | Each series potentially separate entity | Varies | Yes per series | High | Moderate | NH doesn't authorize Series LLCs natively |
| **Multi-LLC Holding** | Each LLC files separately or consolidated | Varies | Maximum | Very High | Good | Full, but expensive to maintain 12+ LLCs |

### Detailed Analysis

**Single-Member LLC (Default):** Simplest. All income is Jeffrey's self-employment income on Schedule C. Subject to 15.3% SE tax on net earnings. NH has no state income tax on individuals, so no state tax on pass-through income. **Problem:** Full SE tax exposure, no wage/distribution split.

**LLC Taxed as S-Corp (RECOMMENDED for Phase 1):**
- File Form 2553 to elect S-Corp taxation
- Jeffrey pays himself a "reasonable salary" (subject to payroll taxes)
- Remaining profits distributed as K-1 income — **not subject to SE tax**
- If generating $200K/year, paying $70K salary and distributing $130K saves ~$20K in SE tax annually
- NH Business Profits Tax (BPT) at 7.5% and Business Enterprise Tax (BET) at 0.5% apply to the entity, but BET credits against BPT
- **Net NH tax burden: ~7.5% on entity profits over $92K threshold (2026)**
- Wait — important: S-Corp pass-through income flows to Jeffrey's 1040. NH taxes the entity via BPT on profits apportioned to NH, but doesn't tax the individual on pass-through income. Need CPA to optimize this.

**C-Corp:**
- 21% federal flat rate + NH BPT 7.5% = ~28.5% on retained earnings
- Double taxation on distributions (qualified dividends at 15-20%)
- **Only makes sense if:** (a) retaining most earnings in treasury, or (b) pursuing QBSS §1202 exclusion
- QBSS requires C-Corp, held 5+ years, active business, <$50M aggregate gross assets
- Could exclude up to $10M (or 10x basis) in capital gains on exit — massive if planning eventual sale

**Wyoming DAO LLC:**
- Wyoming W.S. §17-31-101 through 17-31-115 (effective July 1, 2021)
- Allows DAOs to register as LLCs with smart contract governance
- **Tax treatment is NOT settled by the IRS** — Wyoming law creates the entity, but federal tax classification follows normal rules
- A DAO LLC with one member = disregarded entity. Multiple members = partnership by default
- Can elect corporate taxation
- **Risk:** IRS could challenge the structure. No published guidance specific to DAO LLCs
- **Recommendation:** Don't start here. Use this as the Phase 2/3 migration target

**Cooperative (Subchapter T):**
- IRC §§1381-1388 allow cooperatives to deduct patronage dividends paid to members
- Effectively single-taxed at the member level
- **Critical problem:** Members must be "patrons" — persons or entities that transact business with the cooperative
- AI agents are not legal persons. They cannot be members of a cooperative
- Jeffrey could be the sole member, defeating the purpose
- **Creative workaround:** Each AI agent could be its own single-member LLC (owned by Jeffrey), and those LLCs could be members of a cooperative. This is the multi-entity approach — legally plausible but extremely expensive and complex
- **Verdict:** Interesting theoretically, impractical at this stage

**Series LLC:**
- Available in Delaware, Wyoming, Illinois, Nevada, others — **not natively in NH**
- Could form in Delaware/Wyoming, register as foreign entity in NH
- Each "series" (one per agent) has its own assets, liabilities, and members
- IRS has **not issued final guidance** on Series LLC taxation (proposed regs in 2010, never finalized)
- Current practice: many practitioners treat each series as separate entity, but this is aggressive
- **Risk:** IRS could collapse all series into one entity
- **Verdict:** Promising concept but regulatory uncertainty too high for now

---

## 3. AI-Generated Income — Tax Classification

### Current Legal Framework

**There is no specific IRS guidance on AI-generated income.** The IRS has not issued rulings, revenue procedures, or notices addressing income produced by autonomous AI systems.

### How It's Currently Classified

Under existing law, AI-generated income is treated as **ordinary business income of the operator/owner.** The reasoning:

1. **AI has no legal personhood.** It cannot own property, earn income, or pay taxes.
2. **The income belongs to whoever controls the AI** — in this case, Jeffrey via the Forge Kingdom entity.
3. **Classification depends on the entity structure**, not the source:
   - Sole prop/SMLLC → Schedule C self-employment income
   - S-Corp → ordinary business income on K-1
   - C-Corp → corporate income
4. **It is NOT passive income** under IRC §469 unless Jeffrey can demonstrate he does not "materially participate" — which is hard when you're the operator/developer. Material participation requires only 500 hours/year or other tests.

### Relevant Analogies

- **Automated trading systems:** Income from algorithmic/automated trading is ordinary business income or capital gains depending on the assets traded. The fact that a computer executes trades doesn't change classification.
- **Vending machines / rental income:** Automated income streams are still active business income if the owner materially participates in the business.
- **AI SaaS companies (OpenAI, Midjourney, etc.):** Structured as C-Corps. Revenue classified as ordinary business income from services/licensing.
- **AI content farms:** Typically sole props or LLCs reporting on Schedule C.

### Potential IRS Positions (Speculative)

The IRS could potentially argue:
- All AI agent income is Jeffrey's **self-employment income** (most likely current position)
- Income from AI agents operating "autonomously" could be recharacterized as **passive** if Jeffrey can prove non-participation (unlikely given his operator role)
- If agents trade crypto, gains/losses follow normal capital gains rules regardless of AI involvement

### Key Precedent Gap

No Tax Court cases, IRS PLRs, or Chief Counsel Advice memos address AI-generated income specifically. The closest analogies:
- **Comm'r v. Banks, 543 U.S. 426 (2005)** — income attribution principles (who earns the income)
- **Lucas v. Earl, 281 U.S. 111 (1930)** — "fruit and tree" doctrine: income taxed to who earns it
- These would support taxing Jeffrey on all AI-generated income

---

## 4. Crypto/Digital Asset Tax Optimization

### Bitcoin Covered Call Strategy

When an agent sells covered calls on Bitcoin holdings:

1. **Premium received:** Taxable when the option expires worthless or is closed
   - If held <1 year: **short-term capital gain** (ordinary income rates)
   - Options premiums are generally short-term regardless of how long you've held the underlying
2. **If option is exercised:** Premium added to the sale price of the underlying Bitcoin
   - Capital gain treatment depends on holding period of the underlying BTC
3. **If option expires worthless:** Premium is short-term capital gain to the writer

**Key issue:** Most crypto options are currently traded on platforms like Deribit (offshore) or LedgerX/CME. The tax treatment varies:

### Section 1256 Contracts (60/40 Rule)

- Section 1256 provides favorable treatment: **60% long-term / 40% short-term** regardless of holding period
- Applies to: regulated futures contracts, foreign currency contracts, non-equity options, dealer equity options
- **Do crypto options qualify?** 
  - **CME Bitcoin futures and options on futures:** YES — these are regulated futures contracts on a designated contract market. They qualify for §1256 treatment.
  - **Deribit, OKX, offshore crypto options:** Almost certainly NO — not traded on a qualified board or exchange
  - **LedgerX (now part of FTX estate, unclear status):** Was a CFTC-regulated DCM, so options there likely qualified
  - **Bitcoin ETF options (IBIT, etc.):** These are equity options on a non-equity underlying — **may qualify** as non-equity options under §1256, but this is debated. Conservative position: they don't qualify because the ETF is an equity security.

**Strategy:** Trade Bitcoin options through CME to get §1256 treatment. The 60/40 split at top rates means ~26.8% blended rate vs 37% all-short-term.

### Opportunity Zones (IRC §1400Z-2)

- Invest capital gains into Qualified Opportunity Zone Funds within 180 days
- **Deferral:** Original gain deferred until 2026 (or earlier disposition) — **this deadline has largely passed** as the original deferral benefit from the 2017 TCJA is expiring
- **Exclusion:** If held 10+ years, **no tax on appreciation** within the OZ investment
- Post-2026, the deferral benefit is gone, but the 10-year exclusion on new gains remains valuable
- **Application:** Could invest AI-generated income/gains into OZ funds for long-term tax-free growth
- **Caveat:** Must be a legitimate OZ fund investing in qualified OZ property. Can't just park crypto.

### Puerto Rico Act 60

- **Export Services:** 4% corporate tax rate on qualifying export service income
- **Individual Investor:** 0% capital gains on gains accrued after becoming a bona fide PR resident
- **Requirement:** Must be a **bona fide resident** of Puerto Rico — 183+ days/year, tax home in PR, closer connection to PR
- **Jeffrey is in NH.** Would need to physically relocate. Not practical unless willing to move.
- If he did move: AI agent income from services to non-PR clients = 4% tax. Crypto gains accrued post-move = 0%
- **Verdict:** Nuclear option. Massive savings but requires genuine relocation.

### Wyoming Crypto Framework

- Wyoming has no state income tax, no corporate tax
- DAO LLC framework as discussed above
- Wyoming defined digital assets as property, provided exemptions from money transmitter laws
- **But:** If Jeffrey operates from NH, Wyoming entity income still flows to Jeffrey's federal return
- Wyoming formation is about entity structure, not direct tax savings (since WY has no income tax anyway, and NH also doesn't tax individual income)

### Self-Directed Solo 401(k) / SEP-IRA

- **Solo 401(k):** Jeffrey as sole operator can contribute up to $23,500 employee deferral + 25% of compensation (employer) up to $69,000 total (2026 limits, approximate)
- **Self-directed:** Can hold crypto, real estate, private equity within the 401(k)
- **Tax benefit:** Contributions are pre-tax (traditional) or post-tax with tax-free growth (Roth)
- **Roth Solo 401(k):** Pay tax now, grow crypto tax-free forever. Very powerful if you expect crypto appreciation.
- **Prohibited transactions:** Cannot use 401(k) assets for personal benefit, can't transact with disqualified persons
- **Can the entity contribute?** Yes, if structured as S-Corp, the entity makes employer contributions on Jeffrey's salary
- **MASSIVE OPPORTUNITY:** Backdoor Roth + mega backdoor Roth strategies could shelter significant income

### Specific Crypto Tax Strategies

1. **Tax-loss harvesting:** Sell losing crypto positions to offset gains. Crypto is NOT subject to wash sale rules (as of 2025 — but the IRS proposed extending wash sale rules to crypto; check current status)
2. **Specific identification:** Use HIFO (highest-in, first-out) to minimize gains
3. **Long-term holding:** Hold BTC >1 year for 15-20% LTCG rate vs 37% short-term
4. **Charitable giving:** Donate appreciated crypto to avoid capital gains entirely + get deduction

---

## 5. Treasury Building Tax Strategies

### Section 199A — Qualified Business Income Deduction

- 20% deduction on Qualified Business Income from pass-through entities (S-Corp, LLC, sole prop)
- **Limitations for high earners (>$191,950 single, 2026 est.):**
  - If "Specified Service Trade or Business" (SSTB): deduction phases out entirely above threshold
  - SSTBs include: consulting, financial services, brokerage — **AI consulting/services could be classified as SSTB**
  - Non-SSTB: deduction limited to greater of 50% of W-2 wages OR 25% of W-2 wages + 2.5% of UBIA (unadjusted basis of qualified property)
- **Key question:** Is AI agent income from an SSTB? If agents provide consulting, coding, analysis → likely SSTB. If they sell products/content/software → likely NOT SSTB.
- **Strategy:** Structure revenue as product/software sales rather than services where possible
- **CRITICAL NOTE:** Section 199A was set to expire after 2025 under TCJA. The "One Big Beautiful Bill Act" (passed mid-2025) extended it. Verify current status for 2026.

### R&D Tax Credits (IRC §41)

- **Does AI agent development qualify?** Almost certainly YES.
- Qualified Research Activities require:
  1. Technological in nature ✓ (AI/ML development)
  2. Elimination of uncertainty ✓ (developing novel AI systems)
  3. Process of experimentation ✓ (training, testing, iterating)
  4. Permitted purpose ✓ (new/improved business component)
- **Credit amount:** ~6.5% of Qualified Research Expenditures (simplified)
- **For startups (<$5M gross receipts, <5 years):** Can offset up to $500K/year of payroll taxes even with no income tax liability
- **Eligible expenses:** Developer salaries, cloud compute costs (65% if contractor), supplies
- **Strategy:** Document ALL development activities meticulously. Time tracking. Technical journals. This is the most audited credit — documentation is everything.
- **Section 174 change (2022):** R&D expenses must now be **capitalized and amortized** over 5 years (domestic) or 15 years (foreign) rather than immediately expensed. This is painful but the R&D credit still applies.

### QBSS — Section 1202

- **Requires C-Corp structure** (not available for LLCs or S-Corps)
- Stock must be acquired at original issuance for money, property, or services
- Corporation must be a Qualified Small Business (<$50M aggregate gross assets)
- Must be held for 5+ years
- **Exclusion:** Up to 100% of gain (for stock acquired after 9/27/2010), capped at $10M or 10x basis
- **Application:** If Forge Kingdom is structured as a C-Corp, Jeffrey's stock qualifies. After 5 years, if the company is worth $10M+, he could sell with up to $10M completely tax-free.
- **Trade-off:** C-Corp means 21% corporate tax + double taxation on distributions. Only makes sense if planning an exit/sale event.
- **Verdict:** Only pursue if serious about building to a $10M+ exit within 5-10 years.

### Depreciation / Cost Segregation

- **Section 179:** Immediately expense up to $1,220,000 (2026 est.) of qualifying equipment
- **Bonus depreciation:** Was 100% through 2022, phasing down 20% per year. In 2026 = **40%** (check if OBBBA restored it)
- **Qualifying assets:** Servers, GPUs, networking equipment, computer hardware
- **Cloud compute:** Typically NOT depreciable (it's an operating expense, immediately deductible)
- **Strategy:** If buying hardware (GPU rigs, Mac Minis, etc.), Section 179 or bonus depreciation provides immediate deduction

### Charitable Strategies

- **Donor-Advised Fund (DAF):** Contribute appreciated crypto, get immediate deduction at FMV, no capital gains. Distribute to charities over time.
- **Charitable Remainder Trust (CRT):** Contribute appreciated assets, receive income stream, remainder goes to charity. Provides income tax deduction + avoids capital gains on contributed assets.
- **Relevant for exit planning** — not immediate concern.

---

## 6. DAO Tax Landscape

### Current US DAO Taxation

**The IRS has not issued specific DAO guidance.** What we know:

1. **IRS Notice 2014-21:** Addresses virtual currency generally. Treats crypto as property. Does NOT address DAOs specifically.
2. **Default classification:** An unincorporated DAO with multiple participants is likely a **general partnership** for tax purposes — the WORST outcome, as it creates joint and several liability and pass-through tax obligations for all "partners."
3. **IRS vs. Ooki DAO (CFTC case, 2022-2023):** The CFTC successfully sued the Ooki DAO, treating token-holder voters as general partners. While this was a regulatory enforcement case (not tax), it established that DAO participants can be treated as partners/members with legal liability.
4. **The "check-the-box" problem:** Without filing Form 8832, a multi-member unorganized DAO defaults to partnership. This means ALL token holders may have K-1 obligations. Practically impossible to comply with.

### Wyoming DAO LLC

- **Wyoming Decentralized Autonomous Organization Supplement** (W.S. §17-31)
- DAOs can register as LLCs, choosing:
  - **Member-managed:** Members vote directly (like token governance)
  - **Algorithmically managed:** Smart contracts govern operations
- **Limited liability protection** for members (like any LLC)
- **Tax treatment:** Follows normal LLC rules — can be disregarded, partnership, or elect corporate taxation
- **Key benefit:** Avoids the "general partnership by default" nightmare
- **Key risk:** Largely untested in courts. No IRS guidance on how algorithmically-managed entities are classified.
- **2024/2025 updates:** Several states (Tennessee, Utah) introduced competing DAO legislation. Wyoming remains the gold standard.

### Token Distribution Tax Events

- **Issuing governance tokens:** If tokens have value at distribution, recipients have ordinary income equal to FMV
- **Airdrops:** Taxable as ordinary income at FMV when received (per IRS guidance on hard forks/airdrops)
- **Staking rewards/governance participation rewards:** Ordinary income when received
- **Treasury token holdings:** If the DAO holds tokens, appreciation is NOT taxed until disposition (if entity structure)
- **Key risk:** Distributing governance tokens to AI agents is meaningless (they can't be taxpayers). Distributing to Jeffrey = income to Jeffrey.

### Treasury Management

- DAO treasury holding crypto: unrealized gains not taxed (assuming entity, not mark-to-market)
- If DAO earns yield (DeFi, staking): ordinary income to the entity/members
- Converting between tokens: potentially taxable events (crypto-to-crypto = disposition)

---

## 7. Precedent Findings

### AI-Generated Income Precedents

**Direct precedents: NONE.** This is genuinely novel territory. No published:
- Tax Court decisions on AI-generated revenue
- IRS Private Letter Rulings on AI income classification
- Revenue Rulings addressing autonomous AI systems

### Closest Analogies

1. **Automated trading systems:** Courts have consistently held that income from automated systems belongs to the operator. No special classification for "machine-generated" income.

2. **Intellectual property created by AI:** The US Copyright Office has ruled AI-generated works are not copyrightable (Thaler v. Perlmutter, 2023). Tax implications: if AI output can't be copyrighted, it may not qualify as "intellectual property" for certain tax provisions (e.g., §1235 patent sales treatment). This is an open question.

3. **Gig economy platforms:** Uber, Lyft, TaskRabbit — platforms that facilitate income generation. Income belongs to the earner (driver), platform takes a cut. By analogy, the AI is the "driver" but since it has no legal personhood, income belongs to the platform (Jeffrey/entity).

### How AI Companies Structure

| Company | Structure | Tax Approach |
|---|---|---|
| OpenAI | C-Corp (capped profit) + Nonprofit parent | Complex hybrid; profits taxed at corporate level |
| Midjourney | Likely C-Corp or LLC | Standard business income |
| Stability AI | C-Corp (UK-based, US subsidiary) | International corporate structure |
| Jasper AI | C-Corp (Delaware) | Standard corporate taxation |
| AI content farms | Typically sole props or simple LLCs | Schedule C income |

### Academic/Legal Literature

Key areas being discussed in law reviews and tax journals:
- **"Taxing Robots" concept:** Some academics (e.g., Xavier Oberson, "Taxing Robots," Edward Elgar, 2019) propose taxing AI systems directly. No jurisdiction has implemented this.
- **EU AI liability frameworks** may eventually influence tax treatment
- **Robot tax proposals** (Bill Gates, 2017; EU Parliament discussions) — never enacted

### International Precedents

| Jurisdiction | AI Income Treatment | Crypto Treatment | Relevance |
|---|---|---|---|
| **Singapore** | No specific AI rules; no capital gains tax; 17% corporate rate | No capital gains tax on crypto | Very favorable; would require relocation |
| **UAE** | 0% personal tax; 9% corporate (>AED 375K) | No capital gains tax | Free zones offer 0% corporate; requires presence |
| **Portugal** | Was crypto-tax-free, changed in 2023; NHR regime for 10 years | <1 year: 28% gains; >1 year: exempt | Less favorable now |
| **Switzerland** | Crypto treated as "movable property"; no capital gains for individuals | Tax-free capital gains for individuals | Canton-dependent; Zug "Crypto Valley" |
| **El Salvador** | Bitcoin = legal tender; 0% tax on BTC gains for foreigners | 0% for foreign-sourced | Practical challenges |

---

## 8. Professional Recommendations

### What You Need

1. **Tax Attorney** (priority #1): For entity structuring, DAO planning, novel AI income questions
2. **CPA with crypto expertise** (priority #2): For ongoing compliance, R&D credit documentation, quarterly estimates
3. **Blockchain/crypto attorney** (if pursuing DAO/token structure): For securities law, DAO governance

### Realistic Cost Estimates

| Service | Cost Range | Notes |
|---|---|---|
| Entity formation (basic LLC) | $500-1,500 | Just the filing; insufficient alone |
| Tax attorney consultation + structuring | $5,000-15,000 | For novel AI + crypto + DAO complexity |
| Full entity setup + operating agreements | $8,000-20,000 | Multiple entities, custom agreements |
| Annual CPA/tax prep (crypto + business) | $3,000-8,000/year | Depends on transaction volume |
| R&D credit study | $3,000-7,000 | First year; less in subsequent years |
| DAO legal framework | $10,000-30,000 | If/when pursuing DAO structure |
| **Realistic Phase 1 budget** | **$10,000-20,000** | Entity setup + first year planning |

**$3-5K is too low** for this complexity. That covers a basic LLC formation and maybe one hour of attorney time. This needs proper structuring.

### Recommended Firms/Practitioners

Look for professionals with **all three** competencies: (1) business taxation, (2) cryptocurrency, (3) emerging tech/DAO:

- **Crypto-native law firms:** Anderson Kill, Debevoise & Plimpton (blockchain practice), Wright & Filippis, Cogent Law Group
- **Crypto-focused CPAs:** Tokentax, CoinTracker's CPA network, Gordon Law Group, Crypto Tax Girl (Lisa Greene-Lewis network)
- **NH-specific:** Look for CPAs familiar with NH BPT/BET optimization
- **DAO-specialized:** LeXpunK, a]o (Aaron Wright's firm), OpenLaw ecosystem practitioners

---

## 9. New Hampshire-Specific Advantages

NH is **one of the best states** for this structure:

### What NH Doesn't Tax
- ❌ No state income tax on wages/salary
- ❌ No state income tax on pass-through business income (at the individual level)
- ❌ No sales tax
- ❌ No capital gains tax (at individual level)
- ❌ No tax on interest and dividends (repealed effective 2025!)

### What NH Does Tax
- ✅ **Business Profits Tax (BPT):** 7.5% on business profits >$92,000 (2026)
- ✅ **Business Enterprise Tax (BET):** 0.5% on enterprise value tax base >$281,000
- BET paid is credited against BPT, so effective rate is ~7.5% (not additive)
- ✅ Property tax (relevant if owning real estate/equipment, but not directly applicable to digital operations)

### Strategic Implications

1. **Pass-through entity + NH = huge win.** S-Corp or LLC income passes to Jeffrey's 1040 with no state income tax. Only the entity-level BPT/BET applies.
2. **Compare to California:** Would face 13.3% state income tax on pass-through income. NH saves tens of thousands annually.
3. **No sales tax:** If selling AI-generated products/services, no NH sales tax collection required (though may owe in customer states for physical goods/taxable services).
4. **Interest & Dividends tax repeal (2025):** Crypto staking rewards, DeFi yield, etc. — even if these were classified as "interest" or "dividends" at the state level, NH no longer taxes them.
5. **NH LLC formation:** Simple, low-cost, annual report $100. No franchise tax.
6. **Privacy:** NH doesn't require public disclosure of LLC members.

### BPT Optimization

- BPT applies to the "business organization" — includes LLCs, S-Corps
- Reasonable salary to Jeffrey (as S-Corp employee) reduces BPT base
- R&D expenses, depreciation, business deductions all reduce BPT base
- **Apportionment:** If revenue comes from out-of-state clients, may be able to apportion some income outside NH, reducing BPT

---

## 10. Recommended Structure

### Phase 1: Now (2026) — Foundation

**Form: New Hampshire LLC, elect S-Corp taxation**

```
Jeffrey Deming (Individual)
    │
    └── Forge Kingdom LLC (NH, S-Corp election)
            │
            ├── Agent 1 Treasury (internal accounting)
            ├── Agent 2 Treasury (internal accounting)
            ├── ...
            ├── Agent 12 Treasury (internal accounting)
            └── Kingdom Treasury (internal accounting)
```

**Why this structure:**
- **Simplest compliant structure** that captures major tax benefits
- S-Corp election eliminates SE tax on distributions (~15.3% savings on non-salary income)
- Section 199A deduction (20% QBI, if not SSTB or under threshold)
- NH BPT at 7.5% is the only state-level tax
- Agent treasuries are **internal accounting categories**, not separate legal entities — avoids multi-entity complexity
- Operating agreement defines the treasury split rules, governance, etc.

**Immediate actions:**
1. Form NH LLC ($100 filing fee)
2. Get EIN from IRS
3. File Form 2553 (S-Corp election) — must file within 75 days of formation or by March 15 for current year
4. Open business bank account
5. Set up payroll for Jeffrey's reasonable salary
6. Engage CPA for quarterly estimated taxes
7. Document R&D activities from day one

### Phase 2: Growth ($100K+ revenue) — Optimization

- **Implement Solo 401(k)** with Roth option — shelter up to $69K/year
- **R&D tax credit study** — could generate $5-15K+ in credits
- **Consider separate IP holding LLC** if agents generate licensable IP
- **Crypto accounting system** — implement proper cost basis tracking (CoinTracker, CoinLedger, or similar)

### Phase 3: Scale ($500K+ revenue) — DAO Transition

**Option A: Wyoming DAO LLC (recommended if DAO governance is a real goal)**
```
Jeffrey Deming
    │
    └── Forge Kingdom Holdings LLC (NH, S-Corp)
            │
            └── Forge Kingdom DAO LLC (Wyoming)
                    │
                    ├── Smart contract governance
                    ├── Agent treasuries (on-chain)
                    └── Kingdom treasury (on-chain)
```

**Option B: C-Corp for QBSS (recommended if planning exit/sale)**
```
Jeffrey Deming
    │
    └── Forge Kingdom Inc. (C-Corp, NH or DE)
            │
            ├── Operations (R&D credits, retained earnings at 21%)
            └── Exit in 5+ years → §1202 exclusion up to $10M
```

### Why NOT the Cooperative / Subchapter T Route

While thematically aligned with the "kingdom" concept:
1. AI agents cannot be legal members/patrons of a cooperative
2. Single-member cooperative defeats the tax purpose (no patronage dividends to deduct)
3. Creating 12 LLCs to serve as cooperative members is expensive ($10K+/year in maintenance) and adds massive compliance burden
4. The IRS would likely look through this structure and challenge it
5. **Better approach:** Achieve the cooperative economics through the operating agreement of a single LLC, with internal treasury accounting

---

## 11. Open Questions for a Tax Attorney

Present these to your tax attorney in priority order:

### Critical (Address Before Formation)

1. **S-Corp vs C-Corp election:** Given the DAO trajectory and potential QBSS benefits, which election optimizes for both near-term cash flow and long-term exit?

2. **SSTB classification:** Do AI agent services (coding, content generation, analysis, trading) constitute a "Specified Service Trade or Business" that would limit Section 199A benefits? Can we structure revenue streams to avoid SSTB classification?

3. **Reasonable salary determination:** What's the defensible "reasonable salary" for an AI systems operator managing 12 agents? Too low invites audit; too high wastes SE tax savings.

4. **NH BPT optimization:** How do we minimize BPT exposure? Can we apportion income out of NH based on customer location? Does the S-Corp election interact with BPT in ways that matter?

### Important (Address Within First Year)

5. **R&D credit eligibility:** Confirm that AI agent development, training, and infrastructure qualify. What documentation standard should we maintain?

6. **Crypto options taxation:** If agents trade Bitcoin covered calls on CME, confirm §1256 treatment. If on Deribit or other offshore platforms, what's the reporting obligation and tax treatment?

7. **Solo 401(k) crypto:** Can the Solo 401(k) hold Bitcoin directly? What custodian do you recommend? Are there prohibited transaction risks if the AI agents interact with the 401(k)'s crypto holdings?

8. **Wash sale rules for crypto:** Has Congress or the IRS extended wash sale rules to digital assets as of 2026? (This was proposed in the Build Back Better Act and subsequent bills.)

### Forward-Looking (Address Before Phase 2/3)

9. **Wyoming DAO LLC + NH holding company:** What's the federal tax treatment of a Wyoming DAO LLC owned by an NH LLC? Does the DAO LLC need its own EIN? How do we handle the transition?

10. **Token issuance:** If we issue governance tokens for the DAO, what are the tax events? Securities law implications? Can tokens be issued to AI agent wallets without creating a taxable event?

11. **International structure:** If some AI agents serve international clients or operate on international platforms, is there a benefit to an offshore subsidiary (e.g., Singapore, Ireland)? At what revenue level does this make sense?

12. **QBSS planning:** If we start as an S-Corp and later convert to C-Corp for §1202 benefits, does the holding period reset? What's the optimal timing?

13. **State nexus:** If AI agents generate revenue from customers in multiple states, do we have income tax nexus in those states? (Economic nexus thresholds, Wayfair implications for services.)

14. **Estate planning:** If Jeffrey wants the Forge Kingdom to outlive him (true DAO), what succession/estate planning should begin now?

---

## Appendix A: Key IRC Sections Referenced

| Section | Topic | Relevance |
|---|---|---|
| §199A | QBI Deduction | 20% deduction on pass-through income |
| §1202 | QBSS Exclusion | Up to $10M tax-free capital gains on exit |
| §1256 | 60/40 Contracts | Favorable treatment for regulated futures/options |
| §1381-1388 | Subchapter T (Cooperatives) | Cooperative taxation framework |
| §41 | R&D Tax Credit | Credit for qualified research expenditures |
| §174 | R&D Expense Amortization | 5-year amortization requirement (post-2022) |
| §179 | Immediate Expensing | Equipment/hardware deduction |
| §469 | Passive Activity Rules | Active vs passive income classification |
| §1400Z-2 | Opportunity Zones | Capital gains deferral/exclusion |
| §401(k) | Retirement Plans | Tax-deferred/Roth retirement savings |

## Appendix B: Estimated Tax Comparison (Year 1, $200K Net Income)

| Structure | Federal Tax | SE/Payroll Tax | NH Tax | Total | Effective Rate |
|---|---|---|---|---|---|
| Sole Prop (Schedule C) | $39,110 | $28,300 | $8,100 | $75,510 | 37.8% |
| S-Corp ($70K salary) | $39,110 | $10,710 | $8,100 | $57,920 | 29.0% |
| S-Corp + 199A (20% QBI) | $31,110 | $10,710 | $8,100 | $49,920 | 25.0% |
| S-Corp + 199A + Solo 401(k) ($69K) | $17,110 | $10,710 | $3,350 | $31,170 | 15.6% |
| C-Corp (retain all) | $42,000 | $0 | $15,000 | $57,000 | 28.5% |

*Estimates are approximate, assume single filer, 2026 rates, standard deduction. Actual results will vary.*

**The S-Corp + 199A + Solo 401(k) combination saves ~$44K/year vs sole proprietorship on $200K income.** This is why proper structuring matters.

---

## Appendix C: Action Item Checklist

- [ ] Engage tax attorney with crypto/AI experience ($2-5K initial consultation)
- [ ] Engage CPA with crypto expertise ($1-2K initial consultation)
- [ ] Form NH LLC (file with NH Secretary of State, $100)
- [ ] File Form 2553 (S-Corp election) within 75 days
- [ ] Obtain EIN (free, IRS.gov)
- [ ] Draft operating agreement with treasury allocation provisions
- [ ] Open business bank account and crypto custody account
- [ ] Set up payroll (Gusto, ADP, or similar — $50-100/month)
- [ ] Implement crypto tax tracking software (CoinTracker, $200-500/year)
- [ ] Begin R&D activity log / time tracking
- [ ] Establish Solo 401(k) before December 31 of first tax year
- [ ] Set up quarterly estimated tax payments (Form 1040-ES)
- [ ] Document all AI agent development for R&D credit substantiation

---

*Research compiled from IRS publications, IRC statutory text, legal commentary, and professional tax guidance. Web search was unavailable during compilation; findings are based on established tax law through early 2026. Verify all current rates, thresholds, and legislative changes with your tax professional.*
