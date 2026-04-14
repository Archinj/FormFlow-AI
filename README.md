# FormFlow AI

**An agentic WordPress plugin that extends Fluent Forms — monitors form performance, uses AI to suggest optimizations, and asks for your approval before changing anything.**

> "Google Optimize is gone. FormFlow AI fills the gap — native to Fluent Forms, at 1% of the price."

---

## What Is FormFlow AI?

FormFlow AI is a WordPress add-on for Fluent Forms (700K+ active installs). It runs four AI agents in the background — analyzing form abandonment patterns, scoring every lead, running A/B tests, and generating follow-up email sequences. When an agent finds something, instead of making changes automatically, it drafts a specific recommendation and puts it in an **approval queue** inside the WP admin.

You see a before/after diff of the proposed form change. You read why the AI suggested it. You click **Approve**, **Start A/B Test**, or **Dismiss**. Nothing touches your live form until you say so.

```
Monitor Forms → Detect Patterns → AI Drafts Fix → Approval Queue → You Approve → Executes → Rollback Available
```

---

## The Four Agents

| Agent | Trigger | What It Does |
|-------|---------|--------------|
| **ConversionAgent** | 200+ submissions OR 100+ abandonments | Analyzes field-level drop-off. Suggests: remove fields, reorder, change labels, add progress bars. Never removes protected fields (email, GDPR consent, payment). |
| **LeadQualifierAgent** | Every form submission | Scores each lead 0–100. Company email domain? +15. Company field filled? +20. Falls back to heuristic scoring if the LLM is unavailable. |
| **ABTestAgent** | Admin starts a test from the queue | Runs a statistical A/B test between form variants. Two-proportion z-test, p < 0.05. Cookie-based session consistency. Never auto-deploys a winner — recommends only. |
| **FollowupSequenceAgent** | 10+ high-score leads without a template | Generates versioned email templates for high/medium/low intent leads. Templates are queued for approval. Globally approved templates auto-send for future high-score leads. |

---

## Who Is It For?

**Small business owners** (plumbers, consultants, HVAC companies) who run quote-request forms on their WordPress site and have no idea which fields are causing people to leave. FormFlow AI tells them in plain English: "38% of visitors abandon at the phone field. Here's a version without it."

**Marketing managers** who spend thousands on Google Ads driving traffic to lead-gen forms and need every percentage point of conversion. They've lost Google Optimize (deprecated Sept 2023) and can't afford Optimizely at $36K/year. FormFlow AI gives them form-specific A/B testing with statistical rigor at $99/year.

**WordPress freelancers and agencies** managing forms across 5–20 client sites. They need one dashboard, one approval queue, and a monthly report they can hand to a client showing "3 optimizations applied, 18% conversion improvement." The Agency plan covers 20 sites for $249/year.

---

## Why Now?

Google Optimize was deprecated in September 2023. It left millions of SMBs without an affordable way to test and optimize their web forms. The alternatives are enterprise-priced: Hotjar $468+/year (diagnostic only, no fixes), VWO $199+/month, Optimizely $36K+/year. FormFlow AI fills this gap at a price point WordPress users actually pay.

Meanwhile, AI has reached the point where it can reliably suggest specific form changes based on abandonment data — not generic advice, but "remove the phone field and move the company field above the message field" with a confidence score and a diff.

---

## Pricing

| Plan | Price | Who It's For |
|------|-------|--------------|
| Starter | $49/year | LeadQualifier + FollowupSequence agents, 1 site |
| Growth | $99/year | All 4 agents, full approval queue, A/B testing, 1 site |
| Agency | $249/year | All agents, up to 20 sites, flat rate |

---

## Key Design Decisions

**Extends Fluent Forms — not a standalone builder.** FormFlow AI hooks into Fluent Forms via `fluentform/rendering_form` and other filters. It doesn't replicate form-building functionality. This keeps the plugin focused and leverages an existing 700K-install ecosystem.

**Approval before action.** Every AI recommendation goes through the queue. Nothing executes until a human clicks Approve. This applies to form changes, A/B test deployments, and email template activation.

**No LLM for math.** A/B test winner determination uses a local two-proportion z-test (p < 0.05). The AI generates form variants and lead scores — it never calculates statistical significance.

**Immutable field protection.** Email, GDPR consent, and payment fields can never be suggested for removal. This constraint is enforced both in the LLM prompt and in post-response validation. A variant that violates it is silently discarded.

**Variant lineage tracking.** Every form change records its lineage: which base form it came from, which variants were applied, in what order. This makes rollback precise and audit trails meaningful.

**Heuristic fallback for lead scoring.** If the LLM call fails (timeout, rate limit, API outage), the LeadQualifierAgent falls back to a rule-based scoring system: company domain +15, company field +20, job title +10, optional fields +5 each. Scoring never stops.

**Batched client-side tracking.** Field-level events (focus, blur, abandon) are batched — sent every 5 events or 5 seconds, whichever comes first. Uses `sendBeacon()` on page unload. No per-keystroke AJAX calls.

---

## Tech Stack

| Layer | Choice |
|-------|--------|
| Language | PHP 8.1+, OOP, PSR-4 autoloading, WPCS |
| WordPress minimum | 6.0 |
| Form extension | Fluent Forms (hooks, filters, render interceptor) |
| Scheduling | WP-Cron + event-based triggers |
| LLM provider | Claude API (primary), OpenAI GPT-4o (fallback) |
| Frontend tracking | Vanilla JS with batched events |
| Admin UI | PHP-rendered WP admin pages + vanilla JS |
| Statistics | Local two-proportion z-test (no external dependency) |

---

## MVP Scope

The MVP ships with **ConversionAgent + LeadQualifierAgent** only. The A/B testing and follow-up email agents ship in v1.1. Agency multi-site dashboard ships in v1.2.

The core hypothesis to validate: **Fluent Forms users will approve AI-generated form changes in an approval queue, and those changes will measurably improve conversion rates.**

### What's in the MVP
- ConversionAgent (field abandonment analysis → AI variant suggestions)
- LeadQualifierAgent (0–100 scoring with heuristic fallback)
- Approval queue with approve/dismiss/rollback
- Growth tier only ($99/year)
- Claude API integration with schema validation

### What's NOT in the MVP
- ABTestAgent (requires traffic minimums — ships v1.1)
- FollowupSequenceAgent (email infrastructure — ships v1.1)
- Agency dashboard and multi-site (ships v1.2)
- Starter tier (added after we know which agent combo works best)
- OpenAI fallback (Claude-only for MVP)

Full scope and kill criteria: [`research/MVP_DEFINITION.md`](research/MVP_DEFINITION.md)

---

## Competitive Landscape

No existing tool offers AI-generated form variant recommendations + approval queue + lead scoring native to Fluent Forms. The gap FormFlow AI fills:

| Capability | FormFlow AI | Hotjar | Nelio A/B | HubSpot | VWO |
|-----------|-------------|--------|-----------|---------|-----|
| AI form variant suggestions | Yes | No | No | No | No |
| Field-level abandonment | Yes | Partial | No | No | Partial |
| Approval queue | Yes | N/A | No | No | No |
| Statistical A/B testing | Yes (z-test) | No | Yes | No | Yes |
| Lead scoring | Yes (0-100) | No | No | Yes ($800/mo) | No |
| Native to Fluent Forms | Yes | No | No | No | No |
| Price | $99/year | $468+/year | $348/year | $9,600+/year | $2,388+/year |

Full analysis: [`research/COMPETITIVE_ANALYSIS.md`](research/COMPETITIVE_ANALYSIS.md)

---

## Financial Projections (Upside-Adjusted)

| Metric | Year 1 | Year 2 | Year 3 |
|--------|--------|--------|--------|
| Customers | ~540 | ~1,628 | ~6,105 |
| ARR | ~$55K | ~$165K | ~$620K |
| LLM API costs | ~$1K-3K | ~$3K-9K | ~$11K-33K |

Blended ARPU: ~$101.50/customer/year. Gross margins: 75–95% depending on tier and submission volume.

Full model: [`research/BUSINESS_MODEL.md`](research/BUSINESS_MODEL.md)

---

## Research Documents

Full product research is in the `/research` folder. Each document links to the detailed analysis behind the decisions above.

| Document | What's Inside |
|----------|---------------|
| [Market Analysis](research/MARKET_ANALYSIS.md) | Fluent Forms 700K+ installs, TAM/SAM/SOM, CRO market $1.62B, timing |
| [User Personas](research/USER_PERSONAS.md) | Marcus (HVAC), Priya (marketing mgr), Jordan (freelancer) — full profiles |
| [Interview Guide](research/CUSTOMER_INTERVIEWS/INTERVIEW_GUIDE.md) | SPIN-based behavioral interview questions for customer discovery |
| [Interview Synthesis](research/CUSTOMER_INTERVIEWS/INTERVIEW_SYNTHESIS.md) | Hypothetical synthesis of 5 respondents — marked UNVALIDATED |
| [Competitive Analysis](research/COMPETITIVE_ANALYSIS.md) | Nelio, Hotjar, HubSpot, VWO, Thrive Optimize — feature matrix and gaps |
| [Customer Discovery Journey](research/CUSTOMER_DISCOVERY_JOURNEY.md) | 5-stage journey, triggers, search queries, watering holes |
| [Value Proposition](research/VALUE_PROPOSITION.md) | Canvas per persona, positioning, elevator pitches, objection handlers |
| [Product Vision](research/PRODUCT_VISION.md) | Vision, principles, 3-phase roadmap (Fluent Forms → multi-builder → SaaS) |
| [Business Model](research/BUSINESS_MODEL.md) | $49/$99/$249 tiers, unit economics, Year 1–3 projections |
| [User Journeys](research/USER_JOURNEYS.md) | 5 journeys: first install, first approval, lead scoring, A/B test, agency |
| [MVP Definition](research/MVP_DEFINITION.md) | Scope, out of scope, launch gates, kill criteria, 20-week timeline |
| [Marketing Plan](research/MARKETING_PLAN.md) | 90-day launch plan, channel strategy, $6-8K Year 1 budget |
| [Research Summary](research/RESEARCH_SUMMARY.md) | Executive overview of all 11 phases |

---

## Before Building

1. **Run 5–10 real customer interviews** using the [Interview Guide](research/CUSTOMER_INTERVIEWS/INTERVIEW_GUIDE.md). The current synthesis is hypothetical.
2. **Prototype the approval queue UI** — show it to 5 non-technical Fluent Forms users and watch them interact.
3. **Contact WPManageNinja** (Fluent Forms creator) about an affiliate partnership. This is the single highest-leverage action in Year 1.
4. **Test LLM prompt quality** with real form field data and abandonment stats before committing to the full build.
