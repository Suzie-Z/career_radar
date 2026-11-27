# Career Radar v1.8.4 — Design

## Product intent
Opportunity first, management second. Deliver a high-quality, evidence-based recurring discovery experience, not an autonomous hiring system. Jobs is the default; Summary is optional.

| Dimension | Design |
|---|---|
| Intent & outcome | Relevant source-supported roles, clear next action |
| Context & personalisation | Optional CV or conversational profile; explicit preferences |
| Triggers & workflow | On demand first, optional scheduled search |
| Tools & data | Trusted job boards, employer sources, permitted indexes, authorised email; evidence tiers |
| Interaction & experience | Summary and Jobs; compact Browse/Focus; direct View & Apply |
| State & memory | Stable job IDs, historical reports, optional verified tracker/application state |
| Feedback & learning | Explicit conversational refinement and outcome reflection; no behaviour-based ranking in beta |
| Guardrails & evaluation | Privacy, uncertainty, evidence, capability fallback, regression tests |

## Logical architecture
```mermaid
flowchart TD
 A[Career profile and explicit preferences] --> C[Filter and profile-fit scoring]
 B[Public sources and optional recruitment alerts] --> D[Discover verify deduplicate]
 D --> C
 C --> E[Jobs default / Summary]
 D --> F[Optional private history]
 G[Authorised application evidence] --> H[Optional Career Hub]
 F --> H
```

## Interaction contract
Two prominent tabs in Jobs, Summary order. Default Jobs, alternative Summary by explicit choice. Compact title/date and toolbar lead straight to cards; no overview above navigation or cards. All aggregate metrics, search recap and general caveats live in Summary. Browse compact cards; Focus one at a time with next/previous and reachable View & Apply. Pale blue header, evidence-based estimated fit, concise match and short/long gaps, salary and material uncertainty. Three separate compact analysis modules: Why you match (blue #24588C), Preparation (teal #166B65), Development gap (amber #855A16); standalone bold labels, concise text, subtle accents and clear spacing, with accessible non-colour fallback. No Save, Not for me, Saved count or feedback sync. Users revisit historical reports or request accessible history. Applied status only from actual evidence or user confirmation. No third main tab. Native viewport fit and durable settings are not guaranteed.

## Data and ranking
Preserve skills 35%, seniority 20%, domain 20%, location 15%, salary 10%; normalise known dimensions, disclose uncertainty. Apply explicit constraints before scoring. No behavioural adjustments, inferred exclusions or application-probability claims. Deduplicate by requisition/canonical URL and normalised employer/title/location; do not merge uncertain matches. Accept specific current trusted-board listings without requiring employer-site confirmation; distinguish employer verification, recruiter verification, trusted-board evidence, snippets and alerts. Exclude known closed roles; bare snippets are leads. Keep source registry, timestamps and access outcomes privately where supported.

## State and safety
History, application evidence, source registry and confirmed preferences are distinct. Never infer Applied from a click. Preserve legacy feedback without using it for ranking or deleting it. No new persistence service or connector required for the basic experience. Verify writes and disclose unavailable history/settings. No hidden telemetry, automatic application or email changes, unauthorised scraping or publication of private records.

## Scope decision
V1.8.1 failed to synchronise saves in the follow-up conversation; retrieval was also reported blocked. The beta removes this dependency rather than claiming a platform fix. User-directed refinement replaces inferred learning. Future persistent feedback requires independently verified end-to-end access. See EVALUATION.md.
