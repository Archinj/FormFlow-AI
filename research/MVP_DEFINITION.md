# FormFlow AI — MVP Definition

**Document version:** 1.0  
**Date:** April 2026  
**Status:** Draft  
**Depends on:** PRODUCT_VISION.md, BUSINESS_MODEL.md, USER_PERSONAS.md, VALUE_PROPOSITION.md

---

## Purpose

This document defines the minimum viable product for FormFlow AI: what ships in v1.0, what explicitly does not, what must be true before we launch, and the numbers that tell us whether the core hypothesis is validated or dead.

The core hypothesis: **Fluent Forms users will approve AI-generated form changes in an approval queue, and those approved changes will produce measurable conversion lift.**

Everything in this document serves that hypothesis. If a feature does not help us prove or disprove it within 90 days of launch, it is not in the MVP.

---

## Table of Contents

1. [MVP Scope (Must Have)](#1-mvp-scope-must-have)
2. [Explicitly Out of Scope for MVP](#2-explicitly-out-of-scope-for-mvp)
3. [Launch Criteria](#3-launch-criteria)
4. [Success / Validation Criteria (First 90 Days)](#4-success--validation-criteria-first-90-days)
5. [Kill Criteria](#5-kill-criteria)
6. [MVP Timeline Estimate](#6-mvp-timeline-estimate)

---

## 1. MVP Scope (Must Have)

### 1.1 What Ships in v1.0

The MVP is: **ConversionAgent + LeadQualifierAgent + approval queue + basic rollback + Growth tier only.**

No other agents. No other tiers. No other form builders.

---

### 1.2 Justification — Why These Two Agents and Nothing Else

**ConversionAgent is the hook.** It answers the question every Fluent Forms user has already asked themselves: "Why do people start my form and not finish it?" Field-level abandonment analysis with plain-English explanations and concrete fix suggestions is the single most compelling capability we can demonstrate. It is the feature that makes a site owner say "I need this" within 30 seconds. Without ConversionAgent, we do not have a product worth evaluating.

**LeadQualifierAgent is the retention mechanism.** ConversionAgent fires monthly (one analysis per form per month). If that is the only agent, users log in once a month, approve or dismiss, and forget about the plugin until next month. LeadQualifierAgent runs on every form submission, scoring leads 0-100 and surfacing results continuously. It gives users a reason to check the dashboard daily. It also validates a second, independent value proposition — lead prioritization — which tells us whether the market wants optimization intelligence, qualification intelligence, or both. Shipping both in the MVP generates this signal from day one.

**ABTestAgent is explicitly excluded.** It requires traffic minimums that most Fluent Forms sites do not meet (two-proportion z-test needs approximately 100+ completions per variant). Shipping an A/B testing agent that tells 80% of users "you don't have enough traffic" is worse than not shipping it at all — it undermines confidence in the entire product. ABTestAgent ships in v1.1 only after we understand the actual traffic distribution of our installed base from v1.0 telemetry.

**FollowupSequenceAgent is explicitly excluded.** Email template management, send timing, deliverability concerns, and integration with FluentCRM / Fluent Forms notifications is its own project. Attempting to ship follow-up email automation alongside an approval queue MVP risks splitting engineering focus across two hard problems (AI recommendation quality and email deliverability) when we need to nail one (AI recommendation quality). FollowupSequenceAgent ships in v1.1.

**Growth tier only ($99/year).** Starter ($49) holds because we do not yet know which two-agent combination is the right entry point — the answer depends on real user behavior data from v1.0. Agency ($249) holds because multi-site architecture is a Phase 3 concern (see PRODUCT_VISION.md, Section 5) and building it prematurely would delay launch by 4-6 weeks for a segment we cannot serve well without centralized dashboards. Launching at $99 with all MVP features included avoids the cognitive overhead of tier comparison and lets us validate willingness-to-pay at the mid-market price point first.

---

### 1.3 Feature Inventory — What "ConversionAgent + LeadQualifierAgent + Approval Queue + Rollback" Actually Means

#### ConversionAgent (v1.0 Scope)

| Feature | Detail |
|---|---|
| Field-level abandonment analysis | Identify which form fields have the highest drop-off rates based on field-level tracking data |
| Field-level event tracking | Client-side JavaScript that tracks field focus, field blur, field time-spent, and form abandonment events; batched and sent to the server to minimize performance impact |
| Client-side batching | Events are collected in a local buffer and flushed on form abandonment, form submission, or a 30-second interval — whichever comes first; no per-keystroke server calls |
| Plain-English explanations | Every recommendation includes a human-readable explanation of why the AI is suggesting this change (e.g., "The Phone Number field had a 41% abandonment rate over the last 30 days — 3.2x higher than any other field on this form") |
| Diff view | Before/after visual comparison showing the current form structure versus the proposed variant, field by field |
| Priority scoring | Each recommendation is scored by severity (how bad is the problem) x confidence (how sure is the AI) x impact (how much would fixing it move the needle), surfaced as High / Medium / Low priority |
| Reasoning transparency | The full reasoning chain — data inputs, pattern matched, confidence factors — is accessible via an expandable "Why this suggestion?" panel on each recommendation |
| Analysis cadence | One full analysis per form per month, triggered via WP-Cron (with Action Scheduler fallback detection and admin notice) |

#### LeadQualifierAgent (v1.0 Scope)

| Feature | Detail |
|---|---|
| Submission scoring | Every Fluent Forms submission is scored 0-100 on lead quality using Claude API analysis |
| Heuristic fallback | If the LLM API is unavailable, unreachable, or returns an error, a rule-based heuristic scorer runs instead — scoring is never skipped due to an API outage |
| Score breakdown | Each score includes a breakdown showing which submission fields contributed positively or negatively to the score, with weights |
| Lead categorization | Submissions are bucketed into High (70-100), Medium (40-69), and Low (0-39) with the threshold configurable |
| Scoring criteria | Configurable per-form: the admin defines what "high quality" means for each form (e.g., business email > personal email, phone number present, budget field filled) |
| Dashboard view | Sortable, filterable list of all scored submissions with score, category, and timestamp |

#### Approval Queue

| Feature | Detail |
|---|---|
| Unified queue | Single admin page showing all pending recommendations from both agents, sorted by priority score (severity x confidence x impact) |
| Approve action | One-click approval that executes the recommended change (e.g., reorder fields, modify label text, add/remove a field) |
| Dismiss action | Dismiss with required reason selection (Not Relevant, Already Addressed, Disagree with Suggestion, Will Address Later) plus optional free-text note |
| Edit-before-approve | Modify the AI's suggestion before approving — change the proposed label text, adjust the field order, etc. |
| Audit log | Every action (approve, dismiss, edit) is logged with timestamp, user, and the full recommendation payload |
| Approve/dismiss dataset | All decisions are stored in a structured, anonymized-export-ready format for future model improvement (per PRODUCT_VISION.md, Principle 3) |
| False positive management | Dismissed recommendations with reasons are tracked and surfaced in a "Dismissed" tab; patterns of repeated dismissals on the same recommendation type trigger suppression of that recommendation type for that form |

#### Rollback

| Feature | Detail |
|---|---|
| Snapshot-before-apply | Every approved change creates a snapshot of the form's pre-change state (field structure, labels, order, conditional logic) |
| One-click rollback | Any approved change can be rolled back from the audit log — restoring the exact pre-change form state |
| Rollback window | No time limit on rollback — any historical change can be reversed as long as the snapshot exists |
| Rollback logging | Rollback actions are logged in the audit trail with the same detail as approve/dismiss |
| Cascading rollback warning | If rolling back a change that has subsequent approved changes built on top of it, surface a warning showing the dependency chain |

#### LLM Integration (v1.0 Scope)

| Feature | Detail |
|---|---|
| Provider | Anthropic Claude API only (user provides their own API key) |
| Credential management | API key stored encrypted in wp_options; validated on save; connection test available |
| Prompt architecture | Structured system prompts per agent; user form data injected as context; response parsed into structured recommendation objects |
| Error handling | Graceful degradation on API errors: LeadQualifierAgent falls back to heuristics; ConversionAgent queues retry on next cron cycle; admin notice on persistent failures |
| Rate limiting | Respects Anthropic rate limits; implements exponential backoff on 429 responses |

#### Admin Experience

| Feature | Detail |
|---|---|
| Dashboard | Single FormFlow AI menu item in WP Admin with sub-pages: Overview, Approval Queue, Lead Scores, Settings |
| WP-Cron health check | On activation, detect hosting environment; if WP-Cron is unreliable (missed scheduled events detected), surface persistent admin notice with link to Action Scheduler setup documentation |
| Onboarding | First-run wizard: enter API key, select forms to monitor, configure lead scoring criteria, confirm cron schedule |
| Notifications | Optional email digest (weekly) summarizing new recommendations pending review and lead score distribution |

---

## 2. Explicitly Out of Scope for MVP

The following items are intentionally excluded from v1.0. Each has a rationale. This list is not a backlog — it is a set of conscious decisions about what we refuse to build until the core hypothesis is validated.

| Excluded Item | Rationale | Planned Release |
|---|---|---|
| **ABTestAgent** | Requires traffic minimums most early adopters will not meet. Shipping it half-functional damages credibility more than omitting it. Needs traffic distribution data from v1.0 installs to set realistic minimum thresholds. | v1.1 |
| **FollowupSequenceAgent** | Email template management + send timing + deliverability is a separate engineering problem. Mixing it into the MVP dilutes focus on the approval queue experience. | v1.1 |
| **Agency tier ($249) / multi-site dashboard** | Multi-site architecture requires centralized data sync, cross-site reporting, and team permission models. This is Phase 3 infrastructure (PRODUCT_VISION.md). Building it before single-site is proven is premature. | v1.2 |
| **Starter tier ($49)** | We do not yet know which two-agent combination is the best entry point. Locking Starter to LeadQualifier + Followup (per BUSINESS_MODEL.md) is a guess. Hold until v1.0 usage data reveals which agents users engage with most. | v1.1 or v1.2 |
| **OpenAI / GPT fallback** | Supporting two LLM providers doubles the prompt engineering and testing surface. Claude-only simplifies launch. OpenAI support adds after we have stable, tested prompts. | v1.1 |
| **Custom prompt editing** | Letting users modify agent prompts is a power-user feature that creates an unpredictable recommendation quality surface. Ship with locked prompts first; evaluate demand from v1.0 feedback. | v1.2+ |
| **WordPress.com compatibility** | WordPress.com hosted sites have restricted plugin capabilities (no arbitrary cron, no external API calls on lower tiers). Supporting this environment requires a fundamentally different architecture. Not worth the engineering cost for a small addressable segment. | No current plan |
| **WPForms / Gravity Forms support** | Phase 2 (PRODUCT_VISION.md). The MVP proves the concept on Fluent Forms only. Multi-builder adapters ship after the Fluent Forms integration is stable and the dataset is growing. | Phase 2 (M18+) |
| **Cross-site benchmarking** | Requires a SaaS data aggregation layer and a mature dataset. Phase 3. | Phase 3 (M36+) |
| **Internationalization (i18n)** | English-only for v1.0. Localization adds after launch if non-English market demand is validated. | v1.2+ |
| **REST API for external integrations** | No public API in v1.0. Internal data structures may change. API stabilizes after v1.1. | v1.2+ |
| **White-label / agency branding** | Requires Agency tier infrastructure. Excluded with that tier. | v1.2 |

---

## 3. Launch Criteria

The following must all be true before submitting FormFlow AI v1.0 to WordPress.org for review.

### 3.1 Functional Requirements

- [ ] ConversionAgent generates at least one recommendation for every monitored form that has 30+ days of field-level tracking data
- [ ] LeadQualifierAgent scores every incoming Fluent Forms submission within 10 seconds of submission (or falls back to heuristic scoring within 2 seconds if API is unavailable)
- [ ] Approval queue displays all pending recommendations sorted by priority score
- [ ] Approve action executes the recommended form change and logs it in the audit trail
- [ ] Dismiss action records the reason and logs it in the audit trail
- [ ] Edit-before-approve modifies the recommendation and then executes the edited version
- [ ] Rollback restores the pre-change form state for any previously approved change
- [ ] Diff view renders a correct before/after comparison for every recommendation type (field removal, field reorder, label change, field addition)
- [ ] Plain-English explanation is present and non-empty for every recommendation
- [ ] Priority scoring (severity x confidence x impact) is computed and displayed for every recommendation
- [ ] Field-level tracking JavaScript loads only on pages containing monitored Fluent Forms (no global script injection)
- [ ] Client-side event batching works correctly (no per-event server calls; batch flush on abandonment, submission, or 30-second interval)

### 3.2 Reliability Requirements

- [ ] Plugin activates cleanly on WordPress 6.4+ with PHP 8.0+ and Fluent Forms 5.0+
- [ ] Plugin deactivation cleans up all scheduled cron events without deleting user data
- [ ] Plugin uninstall offers option to delete all FormFlow AI data or retain it
- [ ] WP-Cron health check correctly detects unreliable cron environments and surfaces admin notice
- [ ] API key validation rejects invalid keys on save and provides a clear error message
- [ ] LeadQualifierAgent heuristic fallback activates correctly when API key is missing, invalid, expired, or rate-limited
- [ ] No PHP warnings, notices, or errors on activation, deactivation, or normal operation with WP_DEBUG enabled
- [ ] Database migrations run cleanly on activation; schema version is tracked for future upgrades
- [ ] All custom database tables use $wpdb->prefix and support WordPress multisite table prefixing (even though multisite is not a v1.0 feature, table structure should not block it later)

### 3.3 Performance Requirements

- [ ] Field-level tracking JavaScript adds less than 5KB gzipped to page weight
- [ ] Client-side event batching adds no more than 1 additional server request per form interaction session (beyond the batch flush)
- [ ] ConversionAgent monthly analysis completes within 60 seconds per form on a standard shared hosting environment (capped at 30 fields per form)
- [ ] LeadQualifierAgent API scoring call completes within 10 seconds (p95); heuristic fallback within 500ms
- [ ] Approval queue page loads within 2 seconds with up to 100 pending recommendations
- [ ] Plugin does not increase WordPress admin page load time by more than 200ms on pages that do not display FormFlow AI UI

### 3.4 Security Requirements

- [ ] API key is encrypted at rest in wp_options (not stored in plaintext)
- [ ] All AJAX endpoints use WordPress nonce verification
- [ ] All database queries use $wpdb->prepare() — no raw SQL string interpolation
- [ ] Form submission data sent to Claude API is limited to field names, field types, and submission values — no WordPress user credentials, admin URLs, or server configuration details are transmitted
- [ ] Capability checks enforce that only users with manage_options can access FormFlow AI settings, approval queue, and lead scores
- [ ] Field-level tracking data is stored in custom tables with appropriate access controls, not in publicly queryable post meta

### 3.5 WordPress.org Compliance

- [ ] Plugin follows WordPress.org Plugin Guidelines (no external service calls without disclosure, no tracking without consent, no premium upsells in the free version if a free version exists)
- [ ] External service usage (Anthropic Claude API) is disclosed in the plugin description and requires explicit user action (entering an API key) before any data is transmitted
- [ ] Plugin uses only WordPress-standard data storage (custom tables via $wpdb, options API, transients) — no proprietary database engines or file-based storage
- [ ] readme.txt and plugin header comply with WordPress.org formatting requirements
- [ ] Plugin passes WordPress.org automated review checks (Plugin Check plugin)
- [ ] License is GPL v2 or later

### 3.6 Documentation Requirements

- [ ] Setup guide: installation, API key configuration, form selection, cron verification
- [ ] Agent reference: what ConversionAgent and LeadQualifierAgent do, how often they run, what data they access
- [ ] Approval queue guide: how to approve, dismiss, edit, and rollback
- [ ] WP-Cron troubleshooting: what to do if cron is unreliable, Action Scheduler setup instructions
- [ ] Privacy documentation: what data is sent to Anthropic, what is stored locally, data retention policy
- [ ] FAQ: common questions surfaced during beta testing

### 3.7 Beta Validation Gate

- [ ] Private beta has run for a minimum of 30 days with a minimum of 15 active sites
- [ ] At least 50 recommendations have been generated across beta sites
- [ ] At least 20 approve/dismiss actions have been recorded
- [ ] No data loss incidents during beta
- [ ] No critical or high-severity bugs remain open
- [ ] Beta user feedback has been reviewed and critical UX issues addressed

---

## 4. Success / Validation Criteria (First 90 Days)

These are the specific numbers that prove the MVP is working. They are measured from the date of public availability on WordPress.org.

### 4.1 Adoption Metrics

| Metric | Target (Day 90) | What It Proves |
|---|---|---|
| Active installs | 200+ | There is sufficient interest in the Fluent Forms ecosystem for an AI-powered add-on |
| Sites generating at least one recommendation | 150+ (75% of installs) | The product works in real environments — agents run, cron fires, recommendations appear |
| API keys successfully configured | 180+ (90% of installs) | Users are willing to provide their own API credentials — the BYOK model is not a blocker |
| Median time from install to first recommendation | Under 48 hours | Onboarding is fast enough that users see value before they forget they installed the plugin |

### 4.2 Engagement Metrics

| Metric | Target (Day 90) | What It Proves |
|---|---|---|
| Approval rate (approved / total surfaced) | 25%+ | At least one in four AI suggestions is good enough that a human says "yes, do this" |
| Dismiss rate with "Not Relevant" reason | Under 30% | Recommendations are contextually appropriate — the AI is not generating generic advice |
| Recommendations acted on (approved + dismissed) vs. ignored | 60%+ acted on | Users are engaging with the queue, not ignoring it |
| Median time from recommendation surfaced to action | Under 7 days | The queue is not becoming a graveyard of unreviewed suggestions |
| Repeat engagement (users who approve or dismiss on 2+ separate days) | 40%+ of active installs | Users come back — this is not a one-time novelty |

### 4.3 Value Delivery Metrics

| Metric | Target (Day 90) | What It Proves |
|---|---|---|
| Approved changes with measurable conversion lift | 30+ across all sites | The North Star metric (PRODUCT_VISION.md, Section 4) is achievable — AI suggestions actually improve forms |
| Lead scoring active (at least 10 submissions scored) | 100+ sites | LeadQualifierAgent is delivering continuous value, not just ConversionAgent's monthly analysis |
| Rollback rate (rollbacks / approvals) | Under 15% | Approved changes are generally correct — users are not constantly undoing AI suggestions |
| At least one user who has approved 5+ recommendations | 10+ users | Power users exist — some segment finds deep, repeated value |

### 4.4 Business Metrics

| Metric | Target (Day 90) | What It Proves |
|---|---|---|
| Paid licenses sold (Growth tier, $99/year) | 100+ | Willingness to pay at $99 is real, not hypothetical |
| Revenue | $9,900+ | Unit economics are directionally viable at Growth tier pricing |
| Refund rate | Under 10% | Buyers are not experiencing immediate regret — the product delivers on the purchase expectation |
| Support tickets per 100 active installs per month | Under 15 | The product is stable enough to scale without linear support cost growth |

### 4.5 Dataset Metrics

| Metric | Target (Day 90) | What It Proves |
|---|---|---|
| Total approve/dismiss decisions recorded | 500+ | The dataset flywheel (PRODUCT_VISION.md, Principle 3) is spinning |
| Decisions with dismiss reasons | 100+ | We have structured signal on what the AI gets wrong — this feeds model improvement |
| Unique form types represented | 10+ distinct form purposes (contact, quote request, demo request, registration, etc.) | The dataset is diversifying across use cases, not concentrated in one form type |

---

## 5. Kill Criteria

These are the signals that the approval-first model is not resonating or the product should pivot. If any of these are true at Day 90, we pause new feature development and conduct a formal review before proceeding.

### 5.1 Hard Kill Signals (Stop and Reassess)

| Signal | Threshold | What It Means |
|---|---|---|
| Approval rate below 10% | Fewer than 1 in 10 recommendations approved | The AI is generating suggestions that humans consistently reject. Either recommendation quality is fundamentally broken or the problem we are solving is not the problem users actually have. |
| Active installs below 50 at Day 90 | Fewer than 50 sites still active | The Fluent Forms market does not want this product at any level of quality. Distribution or positioning failure. |
| "Not Relevant" dismiss rate above 60% | More than 6 in 10 dismissed recommendations marked "Not Relevant" | The AI is not understanding user context. Recommendations feel generic and disconnected from the actual form and business. This is a fundamental model/prompt problem, not a UX problem. |
| Paid licenses below 25 at Day 90 | Fewer than 25 paid users | People will install it for free but will not pay $99/year. The value proposition does not clear the payment threshold. |
| Rollback rate above 40% | More than 4 in 10 approved changes get rolled back | Users are approving changes that turn out to be wrong. The approval queue is not giving users enough information to make good decisions, or the AI's suggestions are superficially plausible but actually harmful. |

### 5.2 Soft Warning Signals (Investigate, Do Not Kill)

| Signal | Threshold | What It Means |
|---|---|---|
| Median time to action exceeds 14 days | Recommendations sit unreviewed for 2+ weeks | The queue is becoming a to-do list that users avoid. May indicate notification failure, dashboard UX problem, or insufficient urgency in recommendation framing. |
| Lead scoring engagement below 30% | Fewer than 30% of installs have 10+ submissions scored | LeadQualifierAgent is not delivering continuous value. Either sites have too little traffic or the scoring is not surfaced prominently enough. |
| Repeat engagement below 20% | Fewer than 20% of users return to the queue on 2+ separate days | The product is a one-time novelty, not an ongoing workflow. Investigate whether the monthly ConversionAgent cadence is too slow to build a habit. |
| Support tickets above 25 per 100 installs/month | High support volume | Product stability or UX clarity issues are creating unsustainable support load. |
| Refund rate above 20% | 1 in 5 buyers request a refund | The purchase expectation does not match the product experience. Likely a messaging or onboarding problem. |

### 5.3 Pivot Indicators (Not Kill, but Redirect)

| Signal | What It Suggests | Possible Pivot |
|---|---|---|
| Users overwhelmingly engage with LeadQualifierAgent but ignore ConversionAgent | Lead scoring is the real value; form optimization is a secondary concern | Pivot to a lead intelligence product and deprioritize form modification recommendations |
| Users request autonomous execution (skip the approval queue) | The approval-first model is friction, not trust-building | Introduce an "auto-approve low-risk changes" mode — but validate this carefully against PRODUCT_VISION.md Principle 1 |
| Agency inquiries exceed individual site owner inquiries 3:1 | The agency segment is the real market, not individual site owners | Accelerate Agency tier and multi-site dashboard; potentially skip Starter tier entirely |
| Users manually edit 50%+ of recommendations before approving | The AI gets the direction right but the details wrong | Invest in recommendation precision; consider a "suggest and let me customize" workflow over "approve as-is" |

---

## 6. MVP Timeline Estimate

Rough milestone gates from development start to public launch. These are calendar estimates, not sprint plans. They assume a team of 2 developers (1 backend/plugin, 1 frontend/dashboard) and 1 product lead, with LLM prompt engineering shared across the team.

### Gate 1 — Foundation (Weeks 1-4)

**Deliverables:**
- Plugin scaffolding: activation/deactivation hooks, database schema, settings page, menu registration
- LLM integration layer: API key management, Claude API client, prompt templating, response parsing, error handling with retry logic
- Field-level tracking JavaScript: event capture, batching logic, server-side storage
- WP-Cron health detection and admin notice system
- Approval queue data model and basic admin list table

**Exit criteria:** Plugin installs cleanly, API key validates, field-level events are captured and stored, cron detection works.

### Gate 2 — Agents (Weeks 5-8)

**Deliverables:**
- ConversionAgent: abandonment analysis logic, recommendation generation, plain-English explanation generation, priority scoring (severity x confidence x impact)
- LeadQualifierAgent: submission scoring via Claude API, heuristic fallback, score breakdown, lead categorization
- Diff view component for form variant comparison
- Reasoning transparency panel ("Why this suggestion?")

**Exit criteria:** Both agents generate real recommendations on test forms. Recommendations include explanations, priority scores, and reasoning. LeadQualifierAgent scores submissions in real-time with working heuristic fallback.

### Gate 3 — Approval Queue and Rollback (Weeks 9-11)

**Deliverables:**
- Full approval queue UI: approve, dismiss (with reason), edit-before-approve
- Change execution engine: apply approved changes to Fluent Forms form structure
- Rollback system: pre-change snapshots, one-click rollback, cascading rollback warnings
- Audit log: full action history with user, timestamp, payload
- False positive management: dismiss tracking, repeated-dismissal suppression
- Dashboard overview page: pending recommendations count, recent lead scores, system health

**Exit criteria:** Complete approve/dismiss/edit/rollback cycle works end-to-end. Audit log captures all actions. Rollback restores forms to exact pre-change state.

### Gate 4 — Polish and Beta Prep (Weeks 12-13)

**Deliverables:**
- Onboarding wizard (API key, form selection, scoring criteria, cron confirmation)
- Weekly email digest (optional)
- Performance optimization pass (tracking JS size, query efficiency, page load impact)
- Security audit (nonce verification, capability checks, SQL injection prevention, API key encryption)
- Documentation: setup guide, agent reference, approval queue guide, WP-Cron troubleshooting, privacy docs

**Exit criteria:** All launch criteria from Section 3 are met except beta validation gate. Plugin is ready for private beta distribution.

### Gate 5 — Private Beta (Weeks 14-18)

**Deliverables:**
- Recruit and onboard 15-25 beta sites (target: mix of business types and form purposes)
- Monitor recommendation quality, approval rates, and system stability daily
- Collect and triage feedback; fix critical and high-severity bugs
- Tune prompts based on real-world recommendation quality observations
- Verify heuristic fallback activates correctly under real API conditions
- Validate rollback on production forms with real data

**Exit criteria:** Beta validation gate (Section 3.7) is met. All critical bugs resolved. Prompt quality is stable (no prompt changes in the last 7 days of beta).

### Gate 6 — WordPress.org Submission and Public Launch (Weeks 19-20)

**Deliverables:**
- Final compliance review against WordPress.org Plugin Guidelines
- Plugin Check plugin pass
- readme.txt finalization
- Submit to WordPress.org for review
- Prepare launch communications (changelog, documentation site, support channel)

**Exit criteria:** Plugin is live on WordPress.org. Growth tier purchase flow is functional. Support channel is monitored.

---

### Total Estimated Timeline: 20 weeks (5 months) from development start to public launch.

**Risk buffers built in:**
- Beta is 5 weeks, not 2 — prompt tuning on real data consistently takes longer than expected
- One week of slack between Gate 5 and Gate 6 for final fixes surfaced in late beta
- WordPress.org review can take 1-10 business days; the timeline assumes 5

**What could compress the timeline:**
- Dropping the onboarding wizard (replace with a settings page and documentation) saves ~1 week
- Reducing beta to 3 weeks saves ~2 weeks but risks launching with undertested prompts
- Neither is recommended for v1.0

---

### Post-MVP Release Sequence

| Release | Target | Key Additions |
|---|---|---|
| **v1.1** | Launch + 8 weeks | ABTestAgent, FollowupSequenceAgent, OpenAI fallback, Starter tier ($49) |
| **v1.2** | Launch + 16 weeks | Agency tier ($249), multi-site dashboard (basic), custom prompt editing, REST API (beta), i18n (top 3 languages) |
| **v2.0** | Launch + 9-12 months | WPForms adapter (Phase 2 start), cross-site benchmarking (early), white-label agency features |

---

*This document is reviewed at each timeline gate and updated based on what we learn. The MVP scope may shrink further if gates reveal that a simpler product validates the hypothesis. It will not expand — scope creep is the most predictable way to kill an MVP.*
