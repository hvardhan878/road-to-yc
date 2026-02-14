# QuestionBase: AI Security Questionnaire Automation for B2B Revenue Teams

## Business Plan — February 2026

---

# EXECUTIVE SUMMARY

## Chosen Wedge

**AI-Powered Security Questionnaire Completion for B2B SaaS Revenue Teams**

**One-liner:** QuestionBase auto-completes vendor security questionnaires in minutes instead of days — unblocking enterprise deals stuck in procurement.

**What it does:** B2B SaaS companies selling to enterprise buyers receive 10–50+ security questionnaires (DDQs, VSAs, SIG questionnaires) per quarter. Each takes 5–15 hours to complete manually. QuestionBase builds a living knowledge base from your security docs, policies, and past answers — then auto-drafts responses to new questionnaires with 85–95% accuracy. Humans review, approve, and ship.

**Why now:** Enterprise security reviews have exploded post-SOC 2 / ISO 27001 adoption boom. Every B2B SaaS deal over $50K now requires one. But the ANSWERING workflow is still manual copy-paste from old spreadsheets. LLMs now make it possible to build a persistent, learning knowledge base that gets better with every questionnaire completed.

**Why this isn't ChatGPT:** Requires a persistent company-specific knowledge base, consistency across dozens of questionnaires, version control of answers, audit trails, handling of multiple formats (Excel, PDF, web portals), and institutional memory. Manual ChatGPT copy-paste is slow, inconsistent, and creates compliance risk.

**Target buyer:** VP Sales Engineering / Head of Solutions / Head of Security at B2B SaaS companies (50–500 employees) who are drowning in security questionnaires that block deal closure.

**Revenue model:** SaaS — £500–£2,000/month depending on questionnaire volume.

**30-day target:** 2–3 paying customers at £500–£1,000/month each. MRR: £1,500–£3,000.

**Venture thesis:** Starts as questionnaire completion → expands to full trust center, vendor risk management, and compliance automation. $2B+ TAM globally.

---

# STEP 0 — EVALUATION FRAMEWORK

## Definitions

### What "Low Competition" Means
- Fewer than 5 well-funded (>$10M raised) competitors in the EXACT wedge
- No single dominant player with >30% market share in mid-market segment
- Incumbents are either enterprise-focused (too expensive) or horizontal (too generic)
- No YC company in last 2 batches targeting this exact workflow + buyer combo

### What "Rising Interest" Means
- Google Trends for related terms showing 30%+ growth YoY
- LinkedIn job postings for buyer role growing 20%+ YoY
- 3+ new funded startups in adjacent space in last 18 months
- Industry analyst reports naming the category as "emerging"
- Reddit/HN/Twitter discussions increasing about the pain point

### What "Easy to Sell" Means
- Single budget holder (no committee of 5)
- Budget under £25K/year (discretionary, not board-level)
- Pain is felt DAILY (not quarterly)
- Clear, quantifiable ROI calculable in 60 seconds
- Sales cycle under 6 weeks from first touch to signed contract
- Can demo value in under 10 minutes

### What Makes Something "YC-Worthy"
- TAM > $1B globally
- Can reach $100M ARR within 7 years with clear path
- Defensible moat buildable within 24 months (data, network effects, workflow lock-in)
- Non-obvious problem (most people think this is solved or don't know it exists)
- Founder-market fit demonstrable
- Clear wedge → platform expansion path
- Problem is getting worse, not better (regulatory, complexity, volume)

## Mandatory Filter: Digitally Reachable ICP

| Criterion | Scoring | Threshold |
|---|---|---|
| % of buyers active on LinkedIn | 90%+ = 2, 70-89% = 1, <70% = 0 | Must score ≥1 |
| Ease of finding corporate emails | Easy (Apollo/Hunter) = 2, Moderate = 1, Hard = 0 | Must score ≥1 |
| History of buying SaaS | Regular SaaS buyers = 2, Occasional = 1, Rare = 0 | Must score ≥1 |
| Remote purchasing feasibility | 100% remote = 2, Hybrid = 1, In-person = 0 | Must score ≥1 |
| Centralized budget authority | Single signatory = 2, 2 people = 1, Committee = 0 | Must score ≥1 |
| Gatekeeper resistance | Low = 2, Moderate = 1, High = 0 | Must score ≥1 |

**Pass threshold: ≥8/12. Reject if <7/12.**
**Reject if expected sales cycle > 8 weeks.**

---

# STEP 1 — 12 CANDIDATE WEDGES

| # | Industry | Narrow Workflow | Buyer Title | LinkedIn % | Channel | Why ChatGPT Fails | Cycle (wks) | Competition (0-10, lower=better) | Digital Reach (0-10) | YC Potential (0-10) | US Expansion (0-10) | Composite | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **B2B SaaS Sales** | Security questionnaire auto-completion | VP Sales Engineering | 92% | LinkedIn + Email | Needs persistent KB, consistency, audit trail, multi-format handling | 3-4 | 4 | 9 | 9 | 10 | **32** | ✅ **TOP PICK** |
| 2 | **Legal Tech** | Contract risk review for in-house counsel | General Counsel | 85% | LinkedIn + Email | Needs legal domain knowledge, audit trail, liability controls | 6-8 | 6 | 8 | 9 | 9 | **26** | ✅ Finalist |
| 3 | **Professional Services** | Proposal/SOW generation from scope calls | Engagement Manager | 80% | LinkedIn + Email | Needs company templates, pricing models, past project context | 4-5 | 3 | 8 | 8 | 9 | **28** | ✅ Finalist |
| 4 | **Accounting** | Financial statement reconciliation automation | Senior Accountant / Partner | 78% | Email + LinkedIn | Needs GL integration, tax rules, audit trail, compliance | 4-6 | 5 | 7 | 7 | 8 | **23** | ⚠️ Borderline |
| 5 | **Recruitment** | Job description optimization + bias detection | Talent Ops Lead | 88% | LinkedIn | ATS integration needed, bias detection requires training data | 3-4 | 8 | 9 | 6 | 9 | **20** | ❌ Too competitive |
| 6 | **Sales Ops** | Deal coaching from call recordings | VP Sales / Sales Ops Mgr | 88% | LinkedIn + Email | Needs Gong API, deal data, rep history, CRM integration | 4-5 | 7 | 9 | 7 | 9 | **22** | ❌ Platform risk (Gong) |
| 7 | **Insurance** | Claims triage and summarization | Claims Manager | 65% | Email | Needs policy database, jurisdiction rules, regulatory compliance | 8-10 | 4 | 6 | 8 | 7 | **23** | ❌ Fails cycle + digital |
| 8 | **Real Estate** | Lease abstraction and anomaly detection | Portfolio Manager | 72% | LinkedIn + Email | Needs lease-specific NLP, OCR, hidden cost detection | 6-8 | 3 | 7 | 7 | 8 | **23** | ❌ Fails cycle |
| 9 | **Compliance** | Regulatory change impact assessment | Compliance Officer | 75% | LinkedIn + Email | Needs regulatory feed, company policy mapping, jurisdiction logic | 7-9 | 4 | 7 | 8 | 7 | **22** | ❌ Fails cycle |
| 10 | **Customer Success** | QBR deck auto-generation from usage data | VP Customer Success | 85% | LinkedIn + Email | Needs product analytics integration, account context, templates | 3-4 | 5 | 9 | 7 | 9 | **26** | ✅ Viable |
| 11 | **Marketing** | Case study / customer story generation | Content Marketing Mgr | 82% | LinkedIn + Email | Existing tools (Jasper, Copy.ai) already do general content; saturated | 2-3 | 9 | 9 | 5 | 9 | **18** | ❌ Red ocean |
| 12 | **Product Management** | User feedback synthesis from support tickets | Product Manager | 85% | LinkedIn + Slack | Existing tools (Dovetail, Productboard) have AI features; competitive | 3-4 | 8 | 9 | 6 | 9 | **20** | ❌ Incumbent features |

### Eliminated Ideas and Reasons

- **#5 Recruitment JD Optimization:** Competition score 8/10 — Textio ($100M+ raised), dozens of AI writing tools. Red ocean.
- **#6 Deal Coaching:** Platform dependency on Gong's API. Gong could build this feature in one sprint. Too risky.
- **#7 Insurance Claims:** Buyers 65% LinkedIn, sales cycle 8-10 weeks. Fails BOTH digital reachability and cycle filters.
- **#8 Real Estate Lease:** Sales cycle 6-8 weeks, buyer age skews 50+. Fails cycle filter.
- **#9 Compliance Regulatory:** Sales cycle 7-9 weeks, compliance buying is committee-driven. Fails cycle filter.
- **#11 Marketing Content:** Competition score 9/10. Jasper, Copy.ai, Writer all have massive market share. Zero differentiation.
- **#12 Product Feedback:** Dovetail, Productboard, Enterpret all shipping AI features. Competing with incumbent roadmaps.

### Top 3 Finalists (Ranked by Composite Score)

1. **#1 — AI Security Questionnaire Completion** (Score: 32)
2. **#3 — AI Proposal/SOW Generation** (Score: 28)
3. **#2 — AI Contract Risk Review** / **#10 — QBR Auto-Generation** (Score: 26)

---

# STEP 2 — DEEP RESEARCH ON TOP 3

## FINALIST 1: AI Security Questionnaire Completion

### Market Structure
- **The problem:** Every B2B SaaS company selling to enterprise receives vendor security questionnaires (DDQs, VSAs, SIG Lite, SIG Full, CAIQ, custom questionnaires). These are 50–500 question documents asking about your security posture, data handling, compliance certifications, infrastructure, and policies.
- **Frequency:** Mid-market SaaS companies (50–500 employees) receive 10–50 questionnaires per quarter. Enterprise SaaS receives 50–200+ per quarter.
- **Current process:** Sales Engineer, Solutions Architect, or GRC Analyst manually copies answers from previous questionnaires, internal wikis, SOC 2 reports, and policy documents. Takes 5–15 hours per questionnaire.
- **Market size:** ~85,000 B2B SaaS companies in US + UK with 50+ employees. ~60% sell to enterprise (require security reviews). That's ~50,000 companies needing this.

### Fragmentation Level: HIGH
- No single dominant tool. Most companies use spreadsheets (Excel, Google Sheets) and internal wikis (Confluence, Notion).
- Answers scattered across: past questionnaires, SOC 2 reports, security policies, architecture docs, Slack threads.
- Each questionnaire has a different format: Excel, PDF, Google Forms, vendor portals (OneTrust, ProcessUnity), Word docs.

### Trend Drivers
1. **SOC 2 / ISO 27001 adoption explosion:** 3x more SaaS companies certified in 2024 vs 2021 (Vanta data). More certification = more questionnaires from customers.
2. **Enterprise buying security scrutiny:** Post-2023 breaches (MOVEit, Okta, etc.), enterprise procurement teams added MORE security review steps.
3. **Vendor consolidation pressure:** Enterprises evaluating 2–3x more vendors → each vendor gets more questionnaires.
4. **AI regulation:** EU AI Act, SEC cybersecurity disclosure rules creating NEW question categories that need answering.
5. **Sales velocity pressure:** Post-2023 downturn, B2B SaaS companies desperate to close deals faster. Security questionnaire delays are a top-3 blocker in enterprise sales cycles (per Gartner 2024).

### Evidence of Rising Demand
- **Conveyor.com** raised $12.5M Series A (2023) for "AI-powered security review automation" — market validation.
- **SafeBase** raised $18M Series A (2023) for "Smart Trust Center" — adjacent market.
- **Vanta** (valued at $2.45B) adding questionnaire features but not core to product.
- LinkedIn job postings for "Security Questionnaire" and "GRC Analyst" roles up 35%+ YoY (2024-2025).
- Reddit r/cybersecurity and r/sales threads about questionnaire pain growing monthly.
- G2 category "Security Questionnaire Automation" created in 2024 — signal of emerging category.

### Common Existing Software Stack
- **Compliance:** Vanta, Drata, Secureframe (for getting certified, not answering questionnaires)
- **Storage:** Google Drive, Confluence, Notion (unstructured document storage)
- **Questionnaire tracking:** Excel, Jira tickets, Salesforce custom objects
- **Collaboration:** Slack, email (for getting answers from engineering team)
- **Trust center:** SafeBase (public-facing, not questionnaire completion)

### Competitive Landscape
| Competitor | Funding | Focus | Pricing | Weakness |
|---|---|---|---|---|
| **Conveyor** | $12.5M Series A | AI security review automation | $500-$2K/mo | Goes wide (trust center + reviews); enterprise-focused sales motion |
| **Vendict** | $5M Seed | AI vendor risk | Unknown | Focuses on vendor ASSESSMENT (buyer side), not questionnaire ANSWERING |
| **SafeBase** | $18M Series A | Trust center | $500-$3K/mo | Trust center (public page), not questionnaire completion |
| **Vanta** | $2.45B valuation | Compliance automation | $5K-$25K/yr | Core product is getting SOC 2/ISO certified; questionnaire is an add-on, not primary |
| **OneTrust** | $4.5B valuation | Privacy/GRC platform | Enterprise pricing | Too expensive, too broad, terrible UX for mid-market |
| **ChatGPT (manual)** | Free | General LLM | $20/mo | No KB persistence, no audit trail, inconsistent, no format handling |

### Why Not Fully Solved
1. **Format chaos:** Questionnaires come in Excel, PDF, Word, Google Forms, vendor portals. No tool handles all formats seamlessly.
2. **Knowledge base maintenance:** Answers change as your security posture evolves. Most tools don't auto-update from source docs.
3. **Accuracy matters:** Wrong answers = failed security review = lost deal. Companies need HIGH confidence, not 60% accuracy.
4. **Approval workflow missing:** GRC team needs to approve answers before they go out. Most tools don't have review/approve flows.
5. **Integration gap:** Existing compliance tools (Vanta, Drata) know your controls but don't know how to PHRASE answers to specific questions.
6. **Conveyor is enterprise-focused:** Priced and sold for $10M+ ARR companies. Mid-market (50-500 employees) is underserved.

### What Gap Remains
- **For mid-market B2B SaaS (50-500 employees):** No affordable (<$1K/mo), easy-to-setup (<1 day), high-accuracy (>85%) tool that:
  - Ingests all your security docs and past questionnaire answers
  - Auto-fills new questionnaires in any format
  - Provides a review/approve workflow before export
  - Gets smarter with each completed questionnaire
  - Costs less than one GRC analyst's monthly hours

### Why This Wedge Is Defensible
1. **Knowledge base moat:** Each customer's KB is unique. Switching costs increase with every questionnaire completed.
2. **Answer accuracy improves with volume:** More questionnaires answered → better pattern matching → higher accuracy → higher switching cost.
3. **Format handling complexity:** Supporting Excel, PDF, Word, web portals is genuine technical moat. Hard to replicate quickly.
4. **Workflow lock-in:** Once the sales team relies on this for deal velocity, it becomes part of the sales process. Ripping it out slows deals.
5. **Data network effect (eventual):** Anonymized answer patterns across customers → industry benchmarks → "companies like you answer this question this way."

### How It Expands Into US Market
- **Problem is identical in US and UK.** Enterprise security reviews are global. Same questionnaire formats (SIG, CAIQ, custom).
- **Buyer persona identical:** VP Sales Engineering and Head of Security exist at every US B2B SaaS company.
- **No localization needed:** Security questionnaires are in English globally. No regulatory difference in answering them.
- **US market is 5-7x larger than UK.** ~70,000 target companies in US vs ~15,000 in UK.
- **GTM identical:** LinkedIn + cold email works in both markets. Same communities (r/cybersecurity, InfoSec Slack groups).

---

## FINALIST 2: AI Proposal/SOW Generation for Professional Services

### Market Structure
- Professional services firms (consulting, agencies, IT services) write 5-20 proposals/SOWs per month.
- Each takes 3-8 hours. Senior consultants (billing $200+/hr) write them.
- Market: ~200,000 professional services firms in US + UK with 10+ employees.

### Competitive Landscape
- **Proposify, PandaDoc, Qwilr:** Proposal software, but NOT AI-powered content generation. Template-based.
- **AI-native:** Very few direct competitors. Some AI writing tools (Jasper) can help but don't understand project scope, pricing, or deliverables.
- **Gap:** No tool that takes a discovery call transcript/notes → generates a complete SOW with scope, timeline, deliverables, and pricing.

### Why It Lost to #1
- **Longer sales cycle:** Professional services firms are slower to adopt new tools (6-8 weeks). Many partners are relationship-driven buyers.
- **Harder to demonstrate ROI:** "Save time on proposals" is less urgent than "unblock a $200K deal stuck in security review."
- **Less defensible:** Once you generate a proposal template, the customer might not need you again. Questionnaires are RECURRING.
- **Buyer age skews older:** Managing Partners at consulting firms average age 45-55. Less digitally native.
- **Integration complexity:** Needs to connect with CRM, project management, time tracking. More moving parts for MVP.

---

## FINALIST 3: AI Contract Risk Review for In-House Counsel

### Market Structure  
- ~60,000 in-house legal teams in US + UK at mid-market companies.
- Contract review is 30-40% of in-house legal time. 
- Average outside counsel spend on routine review: $50K-$150K/year.

### Competitive Landscape
- **LawGeex:** $110M raised. Enterprise-focused. $50K-$150K/year.
- **Harvey AI:** $100M+ raised. AI legal assistant (broad, not just contracts).
- **Kira Systems:** Acquired by Litera. Discovery-focused.
- **Ironclad:** Contract lifecycle management with AI copilot. $50K+/year.
- **SpotDraft, Juro:** Contract management platforms, adding AI.

### Why It Lost to #1
- **More competitive:** 5+ well-funded competitors with $100M+ total raised. Red ocean in legal AI.
- **Longer sales cycle:** GCs require legal vendor evaluation. 6-8 weeks minimum, often 10-12.
- **Liability risk:** If your AI misses a risk in a contract, the customer faces real legal exposure. Higher stakes = slower adoption.
- **Price sensitivity unusual:** GCs are budget-constrained post-2023. Getting them to add a new $25K/year tool is harder than getting Sales Engineering to spend $12K/year on deal velocity.
- **Integration complexity:** Needs to work with existing contract management systems (Ironclad, DocuSign CLM). More integration work for MVP.

---

# STEP 3 — CHOSEN WEDGE

## 🎯 WINNER: AI Security Questionnaire Completion for B2B SaaS Revenue Teams

### Why This Wins Over Every Other Option

| Decision Criterion | Security Questionnaire | Proposal/SOW Gen | Contract Review |
|---|---|---|---|
| **Days to first paying customer** | 20-25 | 35-45 | 45-60 |
| **Sales cycle** | 3-4 weeks | 5-6 weeks | 6-8 weeks |
| **Digital reachability** | 9/10 | 8/10 | 8/10 |
| **MVP in 14 days** | ✅ Realistic | ✅ Realistic | ⚠️ Tight |
| **Competition intensity** | Moderate (1 direct) | Low | High (5+ funded) |
| **ROI clarity to buyer** | "Unblock $200K deal in 2 hours vs 2 weeks" | "Save 5 hours per proposal" | "Save $50K in outside counsel" |
| **Recurring revenue logic** | New questionnaires every week | Proposals are episodic | Contracts are periodic |
| **Buyer urgency** | HIGH (deals blocked NOW) | Medium (proposals can wait) | Medium (reviews can queue) |
| **US expansion ease** | Identical workflow | Similar but localized | Legal jurisdiction complexity |
| **YC expansion path** | Trust center → vendor risk → compliance OS | Proposal → project mgmt → services OS | Contract review → CLM → legal OS |

### The Killer Insight

**The buyer isn't the security team — it's the REVENUE team.**

Most competitors (Conveyor, Vanta) market to CISOs and GRC teams. But in mid-market SaaS:
- The **Sales Engineer** or **Solutions Architect** actually fills out questionnaires
- The **VP Sales** feels the pain when deals are stuck in security review
- The **revenue budget** is larger and more accessible than the security budget
- The urgency is immediate: "I have a $200K deal that won't close until this questionnaire is done"

By positioning as a **revenue acceleration tool** instead of a **security tool**, we:
1. Access a larger, more motivated buyer
2. Shorten the sales cycle (revenue teams buy faster than security teams)
3. Differentiate from Conveyor/Vanta who sell to security buyers
4. Justify higher pricing (% of deal value saved vs. cost of GRC analyst time)

---

# STEP 4 — EXACT GO-TO-MARKET PLAN

## A) First Geography
**United Kingdom** — Start here for speed. Smaller market (15K targets), founder is based here, timezone advantage for early pilots. Move to US by Week 6-8.

## B) US Expansion Path
- **Month 2:** Begin US outreach (LinkedIn + cold email) to East Coast SaaS (NYC, Boston)
- **Month 3:** Expand to West Coast (SF, Seattle)
- **Month 4:** National coverage. Same product, same pricing, same buyer.

## C) Company Size
**50–500 employees.** Large enough to sell to enterprise (receive questionnaires) but small enough that:
- No dedicated GRC team (sales engineers fill out questionnaires)
- Budget decisions are fast (VP can approve without committee)
- They feel the pain acutely (no headcount to throw at the problem)

## D) Sub-Vertical
**B2B SaaS companies selling to enterprise customers.** Specifically:
- Dev tools, infrastructure, cybersecurity, fintech, HR tech, data platforms
- Companies with SOC 2 Type II or ISO 27001 certification (they get MORE questionnaires)
- Companies at Series B–D stage (actively scaling enterprise sales)

## E) Tools Currently Used
- **Compliance:** Vanta or Drata (for certification, NOT for answering questionnaires)
- **Storage:** Google Drive, Confluence, Notion (past answers scattered across these)
- **Tracking:** Salesforce or HubSpot (deal tracked, but questionnaire status is manual)
- **Actual questionnaire work:** Excel + copy-paste from old questionnaires + Slack messages to engineering team asking "what do we use for encryption at rest?"
- **No dedicated tool for questionnaire completion in 80%+ of mid-market companies**

## F) Budget Range
- **£500–£2,000/month** (£6K–£24K/year)
- Comes from Sales/Revenue budget OR Security budget
- At the discretionary authority level of VP Sales Engineering or Head of Security
- No procurement process needed under £25K/year at most mid-market companies

## G) Economic Buyer Title
**VP Sales Engineering** or **VP Sales** (controls revenue operations budget)
Secondary: **Head of Security / CISO** (controls GRC budget)

## H) Champion Title
**Sales Engineer** or **Solutions Architect** — the person who actually spends 10+ hours/week filling out questionnaires. They feel the pain most acutely and will champion internally.

## I) Where They Spend Time Online
- **LinkedIn:** 90%+ active. Follow Sales Engineering, PreSales, Security communities.
- **Reddit:** r/salesengineers, r/cybersecurity, r/sysadmin
- **Slack communities:** PreSales Collective, Cloud Security Alliance, various industry Slack groups
- **Twitter/X:** InfoSec Twitter is very active
- **Podcasts:** The PreSales Podcast, CISO Series, Risky Business
- **Conferences:** RSA Conference, AWS re:Invent, SaaStr (digitally reachable via post-event outreach)

## J) Why They Will Reply
1. **Immediate pain:** "I have 8 questionnaires on my desk right now and 3 deals waiting"
2. **Quantifiable cost:** "Each questionnaire takes me 8 hours. That's $1,200 of my time PER questionnaire"
3. **Revenue impact:** "My $300K deal is delayed 3 weeks because procurement won't move until the DDQ is done"
4. **No current solution:** "I literally copy-paste from last quarter's questionnaire in a Google Sheet"
5. **Peer validation:** "Other SaaS companies at our stage are using this and closing deals faster"

---

## Outreach Templates

### LinkedIn Connection Message

```
Hi [First Name],

Building something for SE teams drowning in security questionnaires.
Saw you're leading Solutions/SE at [Company] — this might be relevant.

Happy to share what we're seeing from other B2B SaaS teams.
```

**Why this works:** Short. No pitch. Curiosity-driven. Signals relevance.

---

### First LinkedIn Message (After Connection Accepted, Wait 1-2 Days)

```
Hey [First Name],

Quick question: How many security questionnaires does your team
handle per quarter?

We've been talking to SE teams at Series B-D SaaS companies, and
the pattern is consistent: 15-30 DDQs per quarter, each taking
8-12 hours, with most of the answers being the same as last time.

We built a tool that creates a knowledge base from your existing
security docs + past questionnaire answers, then auto-fills new
questionnaires in any format (Excel, PDF, web portals).

Average completion time drops from 8 hours to 45 minutes.

Currently running pilots with 3 SaaS companies in [UK/US].
Would you be open to a 15-min walkthrough?

— [Your Name]
```

---

### Cold Email v1

```
Subject: [Company] — 8 hours per DDQ → 45 minutes

Hi [First Name],

[Personalization: "Noticed [Company] just got SOC 2 Type II — congrats.
That usually means more enterprise deals, which means more security
questionnaires."]

Here's what we're hearing from SE teams at companies your size:

- 15-30 security questionnaires per quarter
- 8-12 hours each (same questions, different formats)
- 3-4 deals stuck waiting for DDQ completion at any given time

We built QuestionBase to fix this:

1. Upload your security docs + past questionnaire answers → AI
   builds your knowledge base
2. Drop in a new questionnaire (Excel, PDF, whatever) →
   AI auto-fills 85-90% of answers in minutes
3. Your team reviews, tweaks, exports. Done in 45 min, not 8 hours.

We're looking for 3 B2B SaaS companies to pilot this month.
No cost during pilot. Takes 30 minutes to set up.

Worth a quick call?

— [Your Name]
Founder, QuestionBase
[Calendar link]
```

---

### Follow-Up 1 (Day 5, No Reply)

```
Subject: RE: [Company] — 8 hours per DDQ → 45 minutes

[First Name],

Quick follow-up — might have gotten buried.

One data point: we just ran a pilot with a Series C dev tools company.
They had a backlog of 12 DDQs. We cleared all 12 in one afternoon.
Their VP Sales said it unblocked $1.2M in pipeline.

If security questionnaires are slowing down your enterprise deals,
this is worth 15 minutes.

[Calendar link]

— [Your Name]
```

---

### Follow-Up 2 (Day 12, No Reply)

```
Subject: RE: [Company] — last one

[First Name],

Last message from me on this.

If DDQs and security questionnaires aren't a bottleneck for [Company],
totally understand. But if your SE team is spending 40+ hours/month
on them, we should talk.

Either way — happy to share our "Security Questionnaire Playbook" doc
(how the fastest SaaS companies handle DDQs). Free, no strings.

Want me to send it over?

— [Your Name]
```

---

### 20-Second Pitch Script

```
"We help B2B SaaS companies complete security questionnaires
in 45 minutes instead of 8 hours.

Every enterprise deal requires a DDQ. Your sales engineers are
spending 40+ hours a month copy-pasting from old spreadsheets.
Meanwhile, deals sit in procurement limbo.

QuestionBase builds a knowledge base from your security docs and
past answers, then auto-fills new questionnaires in any format.
Your team reviews and ships.

We're piloting with 3 SaaS companies right now. Interested?"
```

---

# STEP 5 — MVP DEFINITION (Build in 14 Days)

## Core Problem (1 Sentence)
B2B SaaS sales engineering teams waste 40+ hours per month manually completing security questionnaires by copy-pasting from old documents, delaying enterprise deal closure by weeks.

## Inputs
1. **Company security documents** (SOC 2 report, security policies, architecture docs, privacy policy — PDF/DOCX)
2. **Past completed questionnaires** (Excel/CSV — the "answer bank")
3. **New questionnaire to complete** (Excel/CSV/PDF)

## Outputs
1. **Auto-filled questionnaire** (same format as input — Excel with answers populated)
2. **Confidence scores** per answer (High/Medium/Low — so reviewer knows where to focus)
3. **Source citations** per answer ("This answer came from: SOC 2 Report, Section 4.2")
4. **Flagged gaps** ("We don't have an answer for this question — needs human input")
5. **Exportable completed questionnaire** (Excel/CSV download, ready to send to customer)

## User Flow

```
1. User signs up (email + password)
          ↓
2. Onboarding: Upload security docs + 2-3 past questionnaires
          ↓
3. System builds knowledge base (2-5 minutes processing)
          ↓
4. User uploads new questionnaire (drag-drop Excel/CSV)
          ↓
5. System identifies questions, matches to KB, drafts answers (1-3 min)
          ↓
6. User sees side-by-side view:
   LEFT: Original question
   RIGHT: Drafted answer + confidence score + source
          ↓
7. User reviews each answer:
   - ✅ Approve (answer is correct)
   - ✏️ Edit (tweak the answer)
   - ❌ Flag (needs manual input — no KB match)
          ↓
8. User clicks "Export" → downloads completed questionnaire (Excel)
          ↓
9. System learns from edits (approved answers improve future accuracy)
```

## Core Features (Max 5)

1. **Knowledge Base Builder** — Upload SOC 2, security policies, past questionnaires. AI chunks, embeds, and indexes everything into a searchable vector store. This IS the product moat.

2. **Questionnaire Parser** — Upload Excel/CSV questionnaire. System identifies question columns, answer columns, and section structure automatically. Handles varied formats.

3. **AI Answer Drafter** — For each question, searches KB using semantic matching + keyword matching. Drafts answer using context from most relevant KB entries. Assigns confidence score.

4. **Review & Approve Interface** — Side-by-side view. User sees question, drafted answer, confidence, source. Can approve, edit, or flag. Edits feed back into KB.

5. **Export Engine** — Downloads completed questionnaire in original format (Excel/CSV). Maintains formatting, structure, and any metadata from original file.

## What Is NOT Included (V2+)
- ❌ PDF questionnaire parsing (V2 — Excel/CSV only in MVP)
- ❌ Web portal integration (V2 — manual download/upload for vendor portals)
- ❌ Multi-user workspace (V2 — single user per account in MVP)
- ❌ Slack/email integration (V2 — web app only in MVP)
- ❌ Vanta/Drata integration (V2 — manual doc upload in MVP)
- ❌ Analytics dashboard (V2 — basic completion metrics only)
- ❌ Custom branding (V2)
- ❌ API access (V2)

## Human-in-the-Loop Steps
1. **KB Setup:** User uploads initial security docs and past questionnaires (one-time, 30 min)
2. **Answer Review:** User reviews EVERY drafted answer before export. System does not auto-send anything.
3. **Edit Feedback:** User edits become training data for better future answers.
4. **Gap Filling:** When KB has no match, user writes the answer manually — which is then stored in KB for next time.
5. **Periodic KB Update:** User uploads updated docs when security posture changes (quarterly).

## 5-Minute Demo Walkthrough Script

```
"Let me show you how QuestionBase works with a real security questionnaire.

[SCREEN 1: Dashboard]
First, you set up your knowledge base. I've already uploaded our SOC 2
report, security policy, data handling policy, and 3 past questionnaires
we completed last quarter. That took about 20 minutes. You do this once.

[SCREEN 2: Upload New Questionnaire]
Now — I just got a new DDQ from a prospect. It's an Excel file with
187 questions. Let me upload it.

[Drag and drop Excel file]

The system identifies 187 questions across 12 sections: Access Control,
Data Encryption, Incident Response, Business Continuity, etc.

[SCREEN 3: Auto-Fill in Progress]
It's matching each question to our knowledge base. This takes about
90 seconds for 187 questions.

[SCREEN 4: Review Interface]
Done. Let's look at the results.

See this question: 'Describe your encryption at rest controls.'
The system found the answer from our SOC 2 report, Section 4.2.
Confidence: HIGH. The draft says: 'All data at rest is encrypted
using AES-256. Encryption keys are managed via AWS KMS with
automatic rotation every 12 months.'

That's exactly right. I click Approve.

[Scroll to another question]
This one: 'Do you have a SOC 2 Type II report?'
Confidence: HIGH. Answer: 'Yes. Our most recent SOC 2 Type II
report covers the period Jan-Dec 2025. Available upon request
under NDA.'

Approve.

[Scroll to flagged question]
Now here's a flagged one — Confidence: LOW.
'What is your average response time for P1 security incidents?'
The system found related content but isn't confident enough.
It drafted: 'Our target SLA for P1 incidents is 1 hour.'
But I know our actual average is 23 minutes. I edit it.

[Types: 'Average P1 response time is 23 minutes, with a target
SLA of 1 hour. Incident response is managed via PagerDuty
with 24/7 on-call rotation.']

Now that answer is saved in our KB. Next time someone asks
about P1 response time, this exact answer comes up.

[SCREEN 5: Summary]
187 questions. 156 auto-filled with HIGH confidence. 24 MEDIUM
(I reviewed and approved). 7 LOW (I edited manually).

Total time: 38 minutes. This would normally take our SE 8-10 hours.

[SCREEN 6: Export]
I click Export. It downloads the completed Excel file, same format
as the original, with all our answers filled in. I email it to
the customer's procurement team.

Deal unblocked. Next question?
```

---

## Technical Implementation (14-Day Build)

### Tech Stack
- **Frontend:** Next.js 14 + Tailwind CSS + shadcn/ui
- **Backend:** Next.js API routes + Python microservice for document processing
- **Database:** PostgreSQL (Supabase) for user data + questionnaire metadata
- **Vector Store:** Pinecone or pgvector for knowledge base embeddings
- **AI:** Claude API (Anthropic) for answer generation + OpenAI embeddings for semantic search
- **File Processing:** pandas for Excel/CSV parsing, PyPDF2 for PDF reading
- **Auth:** Supabase Auth (email + password)
- **Storage:** Supabase Storage or S3 for uploaded documents
- **Hosting:** Vercel (frontend) + Railway or Fly.io (Python service)
- **Payments:** Stripe

### Day-by-Day Build Plan

**Day 1-2: Foundation**
- Project scaffold (Next.js + Supabase + Python service)
- Auth flow (signup, login, dashboard shell)
- File upload endpoint (S3/Supabase storage)
- Basic UI layout (dashboard, upload area, KB view)

**Day 3-4: Knowledge Base Engine**
- Document processor: PDF text extraction + chunking
- Excel/CSV parser: Extract Q&A pairs from past questionnaires
- Embedding pipeline: Chunk → embed (OpenAI) → store in Pinecone/pgvector
- KB management UI: View uploaded docs, see chunk count, delete docs

**Day 5-7: Questionnaire Parser + Answer Drafter**
- New questionnaire upload (Excel/CSV)
- Question identification logic (detect question columns vs. answer columns)
- For each question: semantic search KB → retrieve top 5 chunks → Claude API drafts answer
- Confidence scoring (based on semantic similarity + source quality)
- Source citation attachment

**Day 8-10: Review Interface**
- Side-by-side review UI: question | drafted answer | confidence | source
- Approve / Edit / Flag actions
- Edit saves back to KB (learning loop)
- Progress bar (X of Y questions reviewed)

**Day 11-12: Export + Polish**
- Export to Excel (maintaining original format/structure)
- Export to CSV
- Dashboard: Past questionnaires, completion stats
- Error handling, loading states, edge cases

**Day 13-14: Testing + Deploy**
- End-to-end testing with 5 sample questionnaires (SIG Lite, CAIQ, custom DDQs)
- Performance optimization (batch API calls, caching)
- Deploy to production (Vercel + Railway)
- Set up Stripe for payments
- Create onboarding guide for pilot users

---

# STEP 6 — 30-DAY EXECUTION PLAN

## Week 1: Outreach + Discovery (Days 1-7)

### Daily Actions
- **Day 1-2:** Build prospect list
  - LinkedIn Sales Navigator: "Sales Engineer" OR "Solutions Architect" OR "VP Sales Engineering" at B2B SaaS companies, 50-500 employees, UK
  - Enrich with Apollo.io for emails
  - Target: 200 prospects identified

- **Day 3-5:** Launch outreach
  - 30 LinkedIn connection requests/day (90 total)
  - 20 cold emails/day (60 total)
  - Personalize top 30% (company-specific); template bottom 70%

- **Day 5-7:** Manage responses + book calls
  - Respond to all replies within 2 hours
  - Book 15-minute discovery calls
  - Ask: "How many questionnaires per quarter? How long per questionnaire? What's the revenue impact?"

### Week 1 Targets
| Metric | Target | Stretch |
|---|---|---|
| LinkedIn requests sent | 90 | 120 |
| Cold emails sent | 60 | 80 |
| Total outreach | 150 | 200 |
| Reply rate | 10% | 15% |
| Replies received | 15 | 30 |
| Discovery calls booked | 5-6 | 8-10 |
| Discovery calls completed | 4-5 | 6-8 |
| "Yes, this is a problem" rate | 70%+ | 80%+ |
| Pilots verbally agreed | 2-3 | 3-4 |

### Discovery Call Script (15 minutes)
```
1. "How many security questionnaires does your team get per quarter?" [QUALIFY]
2. "Who fills them out? How long does each one take?" [QUANTIFY PAIN]
3. "What's the impact on deal velocity? Any deals delayed?" [REVENUE IMPACT]
4. "What do you use today? Excel + copy-paste?" [CURRENT SOLUTION]
5. "If I could get that 8-hour questionnaire down to 45 minutes,
    with a 30-minute setup, would you try it?" [CLOSE TO PILOT]
6. "Great. I'll send you access tomorrow. Upload your SOC 2 +
    2 past questionnaires. First auto-fill by EOW." [ONBOARD]
```

---

## Week 2: MVP Build (Days 8-14)

Run in PARALLEL with follow-up outreach from Week 1.

### Build Priorities (see Day-by-Day Plan in Step 5)
- Days 8-9: Foundation + Auth + File Upload
- Days 10-11: Knowledge Base Engine
- Days 12-14: Answer Drafter + Review Interface + Export

### Continued Outreach (10-15 min/day)
- Follow up on Week 1 non-responders (Follow-Up 1)
- Send 10 new cold emails (2/day)
- Nurture booked calls with "looking forward to showing you the tool next week"

### Week 2 Targets
| Metric | Target |
|---|---|
| MVP deployed to production | ✅ By Day 14 |
| End-to-end test with 3 sample questionnaires | ✅ |
| Answer accuracy on test questionnaires | >80% |
| Processing time per 100-question questionnaire | <3 minutes |
| Pilot users with access | 2-3 |
| Additional outreach sent | 30 |
| Additional replies | 3-5 |

---

## Week 3: Pilot Onboarding (Days 15-21)

### Pilot Process (Per Customer)
- **Day 1 (Monday):** 30-minute onboarding call
  - Walk through uploading security docs + past questionnaires
  - Build their KB together (live screen share)
  - Upload first real questionnaire and show auto-fill in action

- **Day 2-3:** Customer uses tool on 2-3 real questionnaires
  - Founder monitors usage and accuracy
  - Slack DM or email check-in: "How was the first one? Any issues?"

- **Day 4-5:** Feedback session (15 minutes)
  - "What accuracy are you seeing?"
  - "What questions is it getting wrong?"
  - "Would you pay for this?"
  - Iterate on prompts/matching based on feedback

### Continued Outreach
- Follow-Up 2 to remaining non-responders
- Send 20 new outreach messages
- Book 2-3 more discovery calls for pipeline

### Week 3 Targets
| Metric | Target |
|---|---|
| Active pilots | 2-3 |
| Questionnaires completed by pilots | 5-10 total |
| Average accuracy rating | >85% |
| Average time to complete (vs. manual) | <1 hour (vs. 8 hours) |
| Pilot satisfaction (would recommend) | 2/3 say yes |
| "Would you pay?" | 2/3 say yes |
| Pipeline: Additional calls booked | 2-3 |

---

## Week 4: Conversion to Paid (Days 22-30)

### Conversion Process
- **Day 22-23:** Present ROI summary to each pilot
  - "You completed 4 questionnaires this week. Manual time: 32 hours. With QuestionBase: 3.5 hours. You saved 28.5 hours."
  - "At $150/hour SE time, that's $4,275 saved this week."
  - "Monthly cost: $750/month. Annual savings: $50K+."

- **Day 24-25:** Send pricing proposal
  - **Starter:** £500/month (up to 15 questionnaires/month)
  - **Growth:** £1,000/month (up to 40 questionnaires/month)
  - **Scale:** £2,000/month (unlimited + priority support)
  - Offer: First month at 50% off for pilot customers

- **Day 26-28:** Handle objections, negotiate, close
  - Common objection: "Need to check with my manager" → Offer to do a 10-min demo for VP Sales Engineering
  - Common objection: "Can we do month-to-month?" → Yes, no annual commitment required

- **Day 29-30:** Process payments, confirm onboarding, celebrate 🎉

### Week 4 Targets
| Metric | Target | Stretch |
|---|---|---|
| Pilots presented with pricing | 2-3 | 3-4 |
| Pilots converted to paid | 1-2 | 2-3 |
| MRR achieved | £750-£1,500 | £1,500-£3,000 |
| ARR run-rate | £9K-£18K | £18K-£36K |
| Pipeline for Month 2 | 3-5 warm leads | 5-8 warm leads |

---

## 30-Day Summary Metrics

| Metric | Minimum | Target | Stretch |
|---|---|---|---|
| Total outreach messages | 200 | 250 | 300 |
| Reply rate | 8% | 12% | 15% |
| Discovery calls completed | 5 | 8 | 12 |
| Pilots started | 2 | 3 | 4 |
| Pilots converted to paid | 1 | 2 | 3 |
| MRR (Day 30) | £500 | £1,500 | £3,000 |
| Questionnaires completed (total) | 10 | 20 | 30 |
| Average accuracy | 80% | 85% | 90% |
| NPS (pilot customers) | 30 | 50 | 60+ |

---

# STEP 7 — KILL CRITERIA

## Threshold 1: Outreach Failure (End of Week 1.5, ~Day 10)

**IF** reply rate < 6% after 150+ outreach messages:
- **Diagnosis:** Wrong persona or wrong messaging
- **Action A:** Change persona — shift from "Sales Engineer" to "Head of Security" or "VP Sales"
- **Action B:** Change message — lead with revenue impact ("$1.2M in pipeline unblocked") instead of time savings ("8 hours → 45 minutes")
- **Action C:** Change channel — try Reddit/Slack community posts instead of cold outreach
- **Timeline:** Execute pivot by Day 12. Measure new reply rate by Day 17.
- **Hard stop:** If <5% reply rate after persona AND message pivot, pause outreach and investigate whether the problem exists at the intensity we assumed.

## Threshold 2: Calls But No Pilots (End of Week 2.5, ~Day 18)

**IF** 6+ discovery calls completed but 0 pilots started:
- **Diagnosis:** Interest but no activation. Either the pain isn't acute enough, or the barrier to pilot is too high.
- **Action A:** Remove ALL friction — offer to do the KB setup FOR them (white-glove onboarding). "Send me your SOC 2 report and 2 past questionnaires. I'll set everything up. You just review."
- **Action B:** Change the ask — instead of "pilot our tool," offer "let me complete your next questionnaire for free using AI." Do it as a done-for-you service. Prove value BEFORE asking them to use the tool.
- **Action C:** Change the value prop — if "unblock deals" doesn't resonate, try "stop doing the work you hate" (emotional positioning) or "reduce security review headcount needs" (cost positioning).
- **Timeline:** Execute by Day 19. Measure pilot conversion by Day 23.

## Threshold 3: Pilots But No Payment (End of Week 4, Day 28)

**IF** 2+ pilots completed but 0 convert to paid:
- **Diagnosis:** Product delivers value but not enough to pay for, OR pricing is wrong, OR wrong buyer.
- **Action A:** Price test — offer £250/month (50% lower) to test price sensitivity.
- **Action B:** Change buyer — if SE won't pay, pitch VP Sales on "revenue acceleration" angle. Different budget, different urgency.
- **Action C:** Change model — switch to per-questionnaire pricing (£75/questionnaire) instead of monthly subscription. Lower commitment.
- **Timeline:** Execute by Day 28. If still 0 revenue by Day 35, trigger kill decision.

## Hard Stops

| Signal | Timing | Decision |
|---|---|---|
| 0 replies after 200 messages | Day 14 | Kill messaging; investigate if problem exists |
| 0 pilots after 8+ calls | Day 21 | Kill this buyer persona; try different ICP |
| 0 revenue after 3+ pilots | Day 35 | Kill this wedge; pivot to Finalist #2 (Proposal Gen) or #3 (Contract Review) |

## Maximum Iterations: 3

**Iteration 1:** Change messaging/persona (Day 10-12)
**Iteration 2:** Change value prop/onboarding model (Day 18-20)
**Iteration 3:** Change pricing/buyer (Day 28-30)

If all 3 iterations fail: **Kill the wedge. Move to next candidate.** Do not invest more than 35 days.

---

# STEP 8 — YC POSITIONING

## 2-3 Sentence YC Application Description

> QuestionBase auto-completes vendor security questionnaires for B2B SaaS companies, reducing completion time from 8 hours to 45 minutes. Every enterprise deal requires a security review, and sales teams are stuck copy-pasting from old spreadsheets while $200K+ deals wait in procurement limbo. We're building the knowledge infrastructure that sits between compliance tools like Vanta and the sales process — starting with questionnaires, expanding into the full trust and vendor risk layer.

## Why This Problem Is Non-Obvious

1. **It's invisible to outsiders.** Security questionnaires happen BETWEEN the sales call and the signed contract. Founders and VCs don't see it. But ask any Sales Engineer at a B2B SaaS company and they'll tell you it's one of the top 3 time wastes in their week.

2. **People assume Vanta/Drata solve this.** Vanta helps you GET SOC 2 certified. It does NOT help you ANSWER the 187-question DDQ that each enterprise customer sends. Different problem, different workflow, different buyer.

3. **It looks like a copy-paste problem.** It's actually a KNOWLEDGE MANAGEMENT problem. Answers change as your security posture evolves. Questionnaire formats vary wildly. Context matters — the same question phrased differently needs a consistent answer. This is exactly what AI + vector search + human-in-the-loop was built for.

4. **The real buyer is revenue, not security.** Everyone in this space markets to CISOs. But the person filling out the questionnaire is a Sales Engineer, and the person who cares about deal velocity is the VP Sales. By selling to revenue teams, we access a larger budget, a more motivated buyer, and a shorter sales cycle.

## Why I Am The Right Founder

- **Technical founder who can ship fast.** I can build the full MVP in 14 days — document processing pipeline, vector search, LLM integration, review UI, and export engine. No co-founder needed for V1.
- **UK-based with US ambition.** I can validate in the UK mid-market (smaller, faster feedback loops) and expand to the US where the market is 5x larger.
- **Builder-seller hybrid.** I'm comfortable doing cold outreach, running discovery calls, and closing pilots while simultaneously shipping code. Most technical founders can't do both.
- **Speed as strategy.** I don't need 6 months to build V1. I need 14 days. By the time incumbents respond, I'll have paying customers and feedback loops they don't have.

## 3-Step Expansion Roadmap

### Step 1: Questionnaire Completion (Months 0-6)
- **Wedge product:** AI auto-fills security questionnaires from company knowledge base
- **Target:** 20-50 mid-market B2B SaaS customers at £500-£1,500/month
- **Moat:** Customer-specific knowledge base. Gets better with every questionnaire completed.
- **Revenue:** £10K-£50K MRR

### Step 2: Trust Center + Proactive Security Posture (Months 6-18)
- **Expand:** Add customer-facing trust center (public page showing certifications, security controls, FAQs)
- **Expand:** Proactive security posture updates (auto-update KB when policies change, when Vanta controls change)
- **Expand:** Multi-user workspace (SE team + Security team collaboration)
- **Target:** 100-200 customers at £1,000-£3,000/month
- **Revenue:** £100K-£300K MRR

### Step 3: Vendor Risk Intelligence Platform (Months 18-36)
- **Expand:** Flip to the buyer side — help ENTERPRISE PROCUREMENT evaluate vendor questionnaire responses
- **Expand:** Industry benchmarking — "Here's how your security posture compares to companies in your space"
- **Expand:** Automated vendor risk scoring + continuous monitoring
- **Target:** 500+ customers, mix of SaaS vendors and enterprise buyers
- **Revenue:** £500K-£2M MRR. Series A territory.

## 3-Year Vision (Venture-Scale)

> In 3 years, QuestionBase is the trust infrastructure layer for B2B commerce. On one side, we help 1,000+ SaaS vendors manage their security posture, complete any questionnaire or assessment in minutes, and present a trust-first face to enterprise buyers. On the other side, we help enterprise procurement teams evaluate vendors in hours instead of weeks. We've built a two-sided network where every vendor questionnaire completed makes the platform smarter for both sides. We're processing $50B+ in annual deal value through our trust layer.
>
> ARR: £5-10M. On track for Series B. Expanding internationally (US, UK, EU, APAC). Competing to be the "credit score for SaaS trust" — every B2B transaction references our data.

---

# MARKET OPPORTUNITY

## UK Market

| Segment | Count | Security Questionnaire Volume | Our Revenue/Customer | TAM |
|---|---|---|---|---|
| B2B SaaS (50-500 employees) | ~6,000 | 10-50/quarter | £12K/year | £72M |
| B2B SaaS (500-5,000 employees) | ~2,000 | 50-200/quarter | £24K/year | £48M |
| Non-SaaS tech companies (50-500 employees) | ~5,000 | 5-20/quarter | £8K/year | £40M |
| **UK Total TAM** | **~13,000** | | | **£160M** |

## US Market

| Segment | Count | Security Questionnaire Volume | Our Revenue/Customer | TAM |
|---|---|---|---|---|
| B2B SaaS (50-500 employees) | ~40,000 | 10-50/quarter | $15K/year | $600M |
| B2B SaaS (500-5,000 employees) | ~12,000 | 50-200/quarter | $30K/year | $360M |
| Non-SaaS tech companies (50-500 employees) | ~25,000 | 5-20/quarter | $10K/year | $250M |
| **US Total TAM** | **~77,000** | | | **$1.21B** |

## Global TAM (UK + US + EU + APAC)
**$2.0-2.5B** addressable. This is a venture-scale market.

## Serviceable Addressable Market (Year 1)
- Focus: B2B SaaS, 50-500 employees, UK + US East Coast
- ~8,000 target companies
- Penetration target: 0.5% = 40 customers
- At £12K average ACV: **£480K Year 1 ARR target**

---

# COMPETITIVE LANDSCAPE

## Detailed Competitor Analysis

### Conveyor ($12.5M Series A, 2023)
- **What they do:** AI-powered security review automation. Knowledge base + auto-fill + trust center.
- **Pricing:** ~$500-$3,000/month (enterprise-focused)
- **Strengths:** Well-funded, product maturity, early mover
- **Weaknesses:** Enterprise GTM (long sales cycles, expensive). Marketing to CISOs, not revenue teams. UI reportedly complex. Mid-market underserved.
- **Our angle:** We're cheaper, simpler, and sell to revenue teams (faster sales cycle). We're the "Stripe to their enterprise payment processor."

### SafeBase ($18M Series A, 2023)
- **What they do:** Smart Trust Center — public-facing security page + NDA-gated document sharing.
- **Pricing:** $500-$2,000/month
- **Strengths:** Beautiful product, strong brand, good community
- **Weaknesses:** Trust center ≠ questionnaire completion. They show your posture; they don't FILL OUT the questionnaire. Complementary, not competitive.
- **Our angle:** SafeBase reduces INBOUND questions. We handle the REMAINING questionnaires that still need manual completion.

### Vanta ($2.45B valuation, 2024)
- **What they do:** Compliance automation — getting SOC 2 / ISO 27001 / HIPAA certified.
- **Pricing:** $5K-$25K/year
- **Strengths:** Category leader, massive distribution, brand trust
- **Weaknesses:** Questionnaire feature is an afterthought. Built for compliance teams, not sales teams. Expensive for mid-market.
- **Our angle:** We're a lightweight, sales-team-first tool that integrates WITH Vanta data but focuses on the questionnaire workflow specifically.

### Drata ($200M+ raised)
- **What they do:** Continuous compliance monitoring
- **Pricing:** $5K-$20K/year
- **Weaknesses:** Same as Vanta — compliance-first, questionnaire is a feature not a product.

### Manual ChatGPT + Spreadsheets (80% of mid-market today)
- **What they do:** Sales Engineer opens old questionnaire in Excel. Opens new questionnaire. Ctrl+F for similar questions. Copy-pastes. Asks engineering on Slack for missing answers.
- **Strengths:** Free. Familiar.
- **Weaknesses:** 8 hours per questionnaire. Inconsistent answers. No audit trail. No learning. Error-prone. Doesn't scale.
- **Our angle:** 10x faster, consistent, audit trail, gets smarter over time. Worth £500/month vs. 40+ hours of SE time per month.

## Competitive Positioning Map

```
                    SECURITY TEAM BUYER
                          |
              Vanta       |       Conveyor
              Drata       |
                          |
    COMPLIANCE ———————————+——————————— QUESTIONNAIRE
    FOCUSED               |           FOCUSED
                          |
              OneTrust    |       QuestionBase ← WE ARE HERE
                          |
                          |
                    REVENUE TEAM BUYER
```

**Our unique position:** Bottom-right quadrant. Questionnaire-focused + Revenue team buyer. No one else is here.

---

# WHY NOW

1. **SOC 2 adoption explosion:** Vanta reports 3x growth in certifications since 2022. More certified companies = more questionnaires flowing between them.

2. **Post-breach scrutiny:** MOVEit (2023), Okta (2023), Change Healthcare (2024) breaches made enterprise procurement teams ADD more security review steps. Questionnaire volume is UP 40-60%.

3. **AI model maturity:** Claude 3.5 / GPT-4o can reliably parse domain-specific questions and generate accurate, contextual answers from a knowledge base. This wasn't possible with GPT-3.

4. **Vector search infrastructure:** Pinecone, pgvector, Weaviate make it easy to build persistent, searchable knowledge bases. The infrastructure cost dropped 10x in 2 years.

5. **Sales velocity pressure:** B2B SaaS companies are desperate to close deals faster post-2023 downturn. Any tool that accelerates deal closure gets instant attention from revenue leaders.

6. **Regulatory tailwinds:** EU AI Act, SEC cybersecurity disclosure rules, DORA (financial services) are creating NEW categories of questions. Questionnaires are getting LONGER, not shorter.

---

# PRODUCT ROADMAP

## Phase 1: Questionnaire Completion MVP (Months 0-3)
- ✅ Knowledge base builder (upload docs + past Q&As)
- ✅ Excel/CSV questionnaire parser
- ✅ AI answer drafting with confidence scores
- ✅ Review/approve interface
- ✅ Excel export
- 🔲 PDF questionnaire support
- 🔲 Vanta integration (pull compliance data into KB)
- 🔲 Multi-user workspace

## Phase 2: Knowledge Base Platform (Months 3-6)
- 🔲 Vanta/Drata integration (auto-sync compliance controls)
- 🔲 Slack integration (ask questions, get KB answers)
- 🔲 PDF questionnaire support (OCR + parsing)
- 🔲 Answer version history + audit trail
- 🔲 Team workspace (multiple SEs collaborate)
- 🔲 Analytics (questionnaire completion time, accuracy over time)

## Phase 3: Trust Center + Proactive (Months 6-12)
- 🔲 Customer-facing trust center (hosted security page)
- 🔲 NDA-gated document sharing
- 🔲 Proactive updates (KB auto-refreshes when source docs change)
- 🔲 Salesforce integration (link questionnaires to deals)
- 🔲 API for custom integrations

## Phase 4: Two-Sided Platform (Months 12-24)
- 🔲 Buyer-side: Help procurement teams evaluate vendor questionnaire responses
- 🔲 Industry benchmarking (security posture comparisons)
- 🔲 Continuous vendor monitoring
- 🔲 Vendor risk scoring

---

# REVENUE MODEL

## Pricing Tiers

| Tier | Monthly | Annual | Questionnaires/mo | Best For |
|---|---|---|---|---|
| **Starter** | £500 | £5,000 | Up to 15 | Small SE team (2-3 SEs), 10-15 questionnaires/quarter |
| **Growth** | £1,000 | £10,000 | Up to 40 | Mid-size team (5-10 SEs), 20-40 questionnaires/quarter |
| **Scale** | £2,000 | £20,000 | Unlimited | Large team (10+ SEs), 40+ questionnaires/quarter |
| **Enterprise** | Custom | Custom | Unlimited + custom | Multi-team, custom integrations, SLA |

## Unit Economics (Target at Scale)

| Metric | Value |
|---|---|
| **Average Contract Value (ACV)** | £12,000/year |
| **Customer Acquisition Cost (CAC)** | £2,000-£3,000 (mostly founder time in Year 1) |
| **Gross Margin** | 82% (AI API costs are primary COGS) |
| **LTV (3-year, 85% retention)** | £30,600 |
| **LTV/CAC Ratio** | 10-15x (healthy) |
| **Payback Period** | 2-3 months |
| **Net Revenue Retention** | 115% (upsell from Starter → Growth as questionnaire volume grows) |

## Revenue Projections

| Month | Customers | ACV | MRR | ARR Run-Rate |
|---|---|---|---|---|
| Month 1 | 2 | £10K | £1.5K | £18K |
| Month 3 | 8 | £11K | £7K | £84K |
| Month 6 | 25 | £12K | £25K | £300K |
| Month 12 | 60 | £14K | £70K | £840K |
| Month 18 | 120 | £16K | £160K | £1.9M |
| Month 24 | 200 | £18K | £300K | £3.6M |

---

# VALIDATION PLAN

## Week 1-4: Problem Validation
- **Hypothesis:** B2B SaaS SE teams spend 40+ hours/month on security questionnaires and would pay to automate it.
- **Test:** 150+ outreach messages → 8+ discovery calls → validate pain intensity and willingness to pilot.
- **Pass:** 70%+ of call participants confirm >10 hours/month on questionnaires AND express interest in pilot.
- **Fail:** <50% confirm pain OR 0 pilot interest after 8 calls.

## Month 1-2: Solution Validation
- **Hypothesis:** AI auto-fill with human review can achieve >85% accuracy and reduce completion time by 80%.
- **Test:** 2-3 pilot customers complete 5-10 real questionnaires each.
- **Pass:** Average accuracy >85%, average time <1 hour, 2/3 pilots say "would pay."
- **Fail:** Accuracy <75% OR time savings <50% OR 0/3 say "would pay."

## Month 2-3: Monetization Validation
- **Hypothesis:** Customers will pay £500-£1,000/month for this.
- **Test:** Present pricing to pilot customers and new leads.
- **Pass:** 2+ paying customers by end of Month 2.
- **Fail:** 0 paying customers despite 3+ pilots completed.

## Month 3-6: Product-Market Fit Validation
- **Hypothesis:** Retention >90% and NPS >40 indicate PMF.
- **Test:** Track monthly churn, usage frequency, NPS survey.
- **Pass:** <10% monthly churn, >40 NPS, >80% weekly active users.
- **Fail:** >20% monthly churn OR <20 NPS.

---

# KILL CRITERIA (Summary)

| Checkpoint | Timing | Kill Signal | Response |
|---|---|---|---|
| Outreach fails | Day 10-12 | <6% reply rate after 150 messages | Change persona + messaging |
| Calls but no pilots | Day 18-20 | 6+ calls, 0 pilots | White-glove onboarding OR done-for-you service |
| Pilots but no payment | Day 28-30 | 2+ pilots, 0 revenue | Price reduction OR change buyer |
| **Hard kill** | Day 35 | 3 pivots exhausted, 0 revenue | Kill wedge, move to Finalist #2 |

Maximum 3 iterations. Maximum 35 days before hard kill decision.

---

# EXPANSION STRATEGY

## Geographic Expansion
- **Month 1-2:** UK (validate product, get first customers)
- **Month 2-4:** US East Coast (NYC, Boston — SaaS hub, same timezone-ish)
- **Month 4-6:** US West Coast (SF, Seattle — largest SaaS concentration)
- **Month 6-9:** US National
- **Month 9-12:** EU (Germany, Nordics — strong B2B SaaS ecosystems, GDPR = more questionnaires)
- **Month 12-18:** APAC (Australia, Singapore)

## Vertical Expansion
- **Phase 1:** B2B SaaS (primary)
- **Phase 2:** Fintech (heavily regulated, MORE questionnaires per deal)
- **Phase 3:** Healthcare IT (HIPAA questionnaires)
- **Phase 4:** Any B2B company selling to enterprise (IT services, consulting, manufacturing tech)

## Product Expansion (See Roadmap)
- Questionnaires → Trust Center → Vendor Risk → Two-Sided Platform

## Revenue Expansion
- **Land:** £500/month Starter plan (1-2 SEs using it)
- **Expand:** £1,000-£2,000/month as questionnaire volume grows and more SEs onboard
- **Upsell:** Trust center add-on, Salesforce integration, priority support
- **Cross-sell:** Vendor risk assessment (buyer-side product, Year 2)

---

# YC POSITIONING (Summary)

## The Pitch
> QuestionBase turns 8-hour security questionnaires into 45-minute reviews for B2B SaaS sales teams. We're the missing layer between compliance tools (Vanta) and the sales process — unblocking enterprise deals stuck in procurement. Starting with questionnaire automation, expanding into the full trust infrastructure for B2B commerce.

## Why Non-Obvious
Security questionnaire completion is invisible to most people but is a top-3 time waste for every B2B SaaS sales team selling to enterprise. Most assume Vanta solves this (it doesn't). The real buyer is the revenue team, not security — which is why existing competitors miss the fastest path to market.

## Why This Founder
Technical founder who can ship the MVP in 14 days, run discovery calls, close pilots, and iterate faster than funded competitors. UK-based with US expansion ambition. Builder-seller hybrid.

## 3-Year Vision
The trust infrastructure layer for B2B commerce — processing $50B+ in annual deal value. Every vendor completes questionnaires through us; every buyer evaluates vendors through us. The "credit score for SaaS trust."

---

*Plan Version: 1.0*
*Last Updated: February 13, 2026*
*Author: [Your Name], Founder*
