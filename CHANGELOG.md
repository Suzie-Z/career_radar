# Changelog

Documented evolution of the instruction-based Career Radar skill. Earlier version details are consolidated where the surviving record does not establish individual changes. Version labels describe design/configuration milestones, not production deployment or universal runtime support.

## v1.8.4 — 27 November 2026 — compact Jobs-first UI / Public Beta

- Move all aggregate overview and search recap to Summary; Jobs starts with cards immediately after compact navigation and toolbar.
- Restore distinct visual hierarchy for Why you match, Preparation and Development gap with blue, teal and amber accents and accessible fallback.
- Preserve v1.8.3 recommendation eligibility, scoring and no-feedback scope. Runtime UI regression pending.
- Public distribution under MIT; independent runtime validation remains pending.

## v1.8.3 — 27 November 2026 — trusted-source recommendation eligibility

- Accept specific credible LinkedIn, SEEK and Indeed listings without mandatory employer-site confirmation; label evidence accurately.
- Preserve hard filters, scoring, deduplication, Jobs-first UI, and no-feedback scope. Up to 10 strong matches, not a quota.
- Update evaluation scenarios; runtime results pending.

## v1.8.2 — 27 November 2026 — simplified Public Beta candidate

- Default to Jobs, with Summary available and optional user-directed landing preference.
- Remove Save, Not for me, Saved counts and behavioural ranking/learning; preserve legacy records without using them for ranking.
- Explicit preference changes through natural language; retain history, source verification, profile fit, optional tracking and recurring search.
- Scope reduction addresses the unreliable user-facing workflow, not the underlying cross-session storage permissions. No runtime regression pass or public publication claimed.

## v1.8.1 — 27 November 2026 — feedback reliability hotfix

- Recorded a failed scheduled-report Save interaction and verified manual recovery.
- Added explicit pending/local/confirmed states, idempotent write/read-back and refreshed-panel fallback.
- Updated existing task instructions; runtime retest pending. Frozen UX unchanged.
- Updated evaluation and voluntary feedback guidance; no public upload.

## v1.8 — 26 November 2026 — frozen UX, private-beta candidate

- Replaced Today with prominent Summary and Jobs navigation; added explicit Applied access and functional shortlist navigation using the same Jobs renderer.
- Finalised equal-width and equal-height preference buttons, stable geometry when Saved toggles, clear external Apply route, compact Focus and Browse, and discreet manual application confirmation alongside email-first tracking.
- Owner reported acceptance after clean-session interaction testing. Earlier screenshot showed an unavailable application route; link reliability, mobile viewport, independent-user and durable state remain unverified.
- Existing personal task configuration was updated in place; this is not deployment of an independent service.
- Public-review package assembled; release status wording updated to reflect owner feedback, with the frozen behavioural specification retained. No public upload or licence selection.

## v1.7 — simplified experience

- Introduced two primary views (then Today and Jobs), compact dashboard, one-panel Focus target and clear Apply link.
- Made saved count navigate to actual shortlist; moved technical audit out of default UI.
- Prioritised authorised email evidence for application progress, retaining manual corrections.

## v1.6 — data source intelligence and portability

- Layered discovery and verification across employer pages, public sources, permitted ATS interfaces and authorised recruitment alerts; source registry, checkpointing and ongoing source discovery.
- Separated My Career Hub from technical records and made portable onboarding and fallbacks explicit.
- Established formal acceptance framework, initial limited-scope evidence and independent testing protocol; no comprehensive external beta completed.

## v1.5 — adaptive feed

- Browse and Focus, Saved collection, stable IDs and explicit feedback events.
- Conservative evidence-based feature grouping, three-distinct-dismissal threshold, conflicting-positive safeguard and ±10 ranking cap; no reasons required, skips neutral, synthetic data excluded.

## v1.4 — recommendation experience

- Compact editorial job cards, evidence-backed match explanations, short/long preparation gaps, verification metadata and follow-ups separated from new recommendations.

## v1.0–v1.3 — core workflow (consolidated)

- Initial onboarding, career profile, search preferences, matching, scoring, application tracking and optional scheduled search.
- Individual version changes are not reconstructed without direct version evidence.
