# Career Radar v1.8.4 — Evaluation

## Current release scope and acceptance
V1.8.4 UI regression (pending): verify Jobs first and first card immediately below compact tabs/toolbar; no aggregate overview outside Summary; Summary holds recommendation/new/application/interview counts and aggregate caveats; verify three separate labelled analysis modules in Browse and Focus with blue/teal/amber accents or readable text fallback; check narrow viewport and reachable View & Apply. Confirm no change to trusted-source eligibility, fit weights, filters, or removed feedback controls. Owner screenshot from v1.8.3 showed 8 recommendations (7 not previously shown in that conversation), overview above tabs and inline analysis labels; this is owner-run evidence, not independent testing or a controlled yield comparison.
V1.8.3 test cases (not run): a specific current LinkedIn, SEEK or Indeed listing with sufficient evidence but no employer page must appear in Jobs; the same vacancy on two sources must appear once; an explicit closure must exclude it; a bare snippet or email alone must remain a lead. Confirm accurate source labels and links, no forced quota, unchanged fit weights and high-fit priority dedup conditions. Compare eligible yield with the previous gate on the same search window; no measured uplift claimed.

The prior owner accepted V1.8 UX and reported daily delivery. Tracker/dashboard read-back and manual save recovery were observed in the development conversation; the scheduled follow-up Save/Unsave path failed, and the owner supplied a screenshot reporting DisabledError for retrieval. This is evidence of a blocked path, not proof of the exact platform root cause. Google Sheets import returned INVALID_ARGUMENT; no native cloud lifecycle was verified. V1.8.2 removes Save/Not for me and behavioural learning; the storage defect is not repaired. Historical failures remain recorded below. No V1.8.2 runtime pass is claimed from packaging.

| Current gate | Status |
|---|---|
| Jobs default, prominent Summary, optional preference | Pending runtime regression |
| No Save/Saved/dismiss/Undo or automatic ranking learning | Specification updated; runtime pending |
| Natural-language preference changes and supported persistence | Pending |
| Browse/Focus and View & Apply | Prior owner UX accepted; new scope regression and mobile pending |
| Trusted-board eligibility and source labelling | Specification updated; runtime pending |
| Public retrieval and source verification | Prior limited pass; broader checks pending |
| Scheduled delivery and dashboard refresh | Prior limited pass; v1.8.2 pending |
| Historical recommendations and paired-run dedup | Pending controlled test |
| Optional email and application evidence | Partial; full lifecycle pending |
| Independent no-CV clean start and reduced capability | Not run |
| Privacy and licence | Targeted static review; MIT licence selected; not a comprehensive privacy audit |

Use actual tool results, not self-reported capability alone. Test a clean session with only SKILL.md; start without CV; verify Jobs landing and navigation; change explicit preferences and check a subsequent search; verify absent controls across both modes, Summary and fallback. Revisit a prior role and recheck its actual URL. Test missing tools and email ambiguity. Record date, environment, version, expected and observed outcome. Do not create real applications or alter live preferences for synthetic testing. Measure relevance, verified-open rate, duplicate rate, source coverage and user-reported activation/retention with denominators. The feedback persistence gates are out of current scope, not passed. Release as beta only after review of remaining limitations and licence.

---
## Archived V1.8.1 evaluation (historical evidence, not current requirements)

# Career Radar v1.8.1 — Evaluation and release readiness

**Prepared:** 26 November 2026; updated 27 November 2026. **Decision:** private-beta candidate; public release not yet approved. This report consolidates the v1.6 evaluation, the independent-testing protocol, owner-reported v1.6–v1.8 testing and recorded personal configuration checks. No new independent runtime test is claimed by this packaging exercise. Personal records, private evidence links, screenshots, account identifiers and task identifiers are deliberately omitted.

## Evidence definitions

- **Pass (limited scope):** observed evidence satisfies only the stated narrow check, not the entire feature.
- **Accepted (owner-reported):** the owner reported satisfactory operation in a test session; not independent verification or external-user acceptance.
- **Blocked:** partial evidence or missing capability prevents complete acceptance.
- **Not run:** required test has not been executed or evidenced.
- **Fail:** an executed test demonstrably violates its criterion. A missing test is not a pass or a fail.

Evidence types: public retrieval; authorised connector query/read-back; owner-reported clean-session use and screenshots; reference-only synthetic policy simulation; task configuration. These are distinct. Do not interpret a configuration change, local preview, or predicted result as production execution.

## 1. Historical baseline (v1.6)

The source evaluation recorded 12 cases: 2 limited passes, 6 blocked, 4 not run, 0 recorded failures. It also recorded nine passing synthetic reference-policy assertions. The original run was a purposive smoke test, not a representative market sample. The v1.6 independent-testing package defined 11 scenarios, all unexecuted when prepared. The subsequent owner tests are additional evidence, not a completion of those 11 independent scenarios.

| Historical observation | Result / limit |
|---|---|
| Four public job URLs checked | 4/4 responses; 3/4 substantive content, including 2 employer forms and 1 recruiter-confirmed listing; 1 JS-only shell |
| Explicit posting date | 1/4 visible |
| Recruitment email query | Ten results with additional page available in evaluation sample; mixed alert and recruiter correspondence; full extraction not tested |
| Reference policy assertions | 9/9 passed in a separate Python reference model, not the agent runtime |
| Technical tracker and dashboard | Readable; prior synthetic feedback rows retrieved; no full durable lifecycle in baseline |
| Privacy review | Targeted static scan of v1.6 skill only; not a comprehensive audit |

Historical public-source observations, not a current vacancy list: [employer board example 1](https://job-boards.greenhouse.io/eucalyptus/jobs/4750931005), [employer board example 2](https://job-boards.greenhouse.io/zipcolimited/jobs/4695383006), [recruiter example](https://galileosearch.com.au/jobs/ai-product-and-adoption-lead-sydney), [JS-dependent example](https://jobs.ashbyhq.com/xero/b8dda96e-f152-49a8-822b-aaa6c178c0db). These are public evidence URLs from the prior evaluation, not current recommendations or personal application records. Recheck before relying on them.

## 2. Owner test and configuration evidence (v1.8)

The owner tested the uploaded Markdown and a CV in a separate conversational session, reviewed the generated job cards, and iterated from v1.6 to v1.8. In the earlier test, the owner reported that one direct employer application route opened and another route was difficult to locate. The v1.8 screenshot showed the Summary/Jobs navigation, All jobs/Applied/Saved filters, Browse/Focus controls and aligned initial feedback controls; it also showed a listing whose availability had not been rechecked and whose application link was unavailable. The owner subsequently reported completing the requested Save, Focus and Summary interactions without issues and accepted the UX. The actual screenshots and private profile are excluded. This does not establish all button states on every viewport, correct application tracking or cross-session state.

The two existing personal tasks were reported updated in place with v1.8 behaviour and configuration read-back. Schedules and permissions were intended to remain unchanged. This is configuration evidence, not an independent service deployment or proof of subsequent daily execution. The existing private tracker recorded this owner acceptance and deployment note, and a later read/write audit confirmed access in the conversation environment. Recruitment-email query summaries corroborated existing records, not full application lifecycle automation. A priority search log recorded partial source coverage and no established qualifying new vacancy; it is not proof of exhaustive market coverage or a controlled deduplication test.

## 3. Current acceptance matrix (19 cases from SKILL.md section 15)

| ID | Test | Status | Evidence and outstanding requirement |
|---|---|---|---|
| R01 | Cold start with only SKILL.md | Blocked | Owner used skill with CV and obtained recommendations; independent clean-start without CV, isolation and progressive onboarding remain unverified. |
| R02 | Public-source discovery | Pass (limited) | Historical public retrieval sample; not a broad v1.8 discovery or coverage test. |
| R03 | Email alert discovery | Blocked | Authorised queries worked; full message classification, sender/identity, paging and incremental checkpoint not fully tested. |
| R04 | Cross-source verification | Blocked | Employer/recruiter sample and owner link check; closed-role negative control and complete role identity mapping pending. |
| R05 | Deduplication across two runs | Not run | Tracker available; no controlled paired-run cohort. |
| R06 | Save / dismiss / undo / unsave | Fail | Scheduled report Save did not persist; manual recovery verified. Hotfix runtime retest and remaining lifecycle pending. |
| R07 | Learning guardrail | Blocked | Nine reference assertions passed; controlled actual-agent ranking and reset not executed. |
| R08 | Scheduled execution | Pass (limited) | Owner received the daily report; tracker and dashboard showed matching run records. Full scheduled connector coverage and repeated execution remain unverified. |
| R09 | Application evidence | Blocked | Existing acknowledgements/interview summaries corroborated; exact lifecycle mapping and ambiguous negative controls pending. |
| R10 | Hub refresh | Pass (limited) | Daily report dashboard snapshot and tracker read-back matched; manual save recovery refreshed both. Automatic feedback-triggered refresh remains unverified. |
| R11 | No connectors / no rich UI | Not run | Protocol ready; no evidenced reduced-capability runtime. |
| R12 | Summary / Jobs navigation | Accepted (owner-reported) | Screenshot and owner acceptance; verify real counts and all routes in independent account. |
| R13 | Focus responsive layout | Blocked | Owner found tested Focus satisfactory; actual mobile and desktop viewport measurement pending. |
| R14 | Saved interaction | Fail | Earlier local UX accepted, but scheduled report count did not update after Save. Hotfix runtime retest pending; original-message refresh may be unsupported. |
| R15 | Preference button geometry | Accepted (owner-reported) | Screenshot initial alignment; owner acceptance of tested interactions; exact before/after dimensions and multiple devices not independently measured. |
| R16 | Applied navigation | Blocked | Filter visible in screenshot; actual evidence-backed collection and manual correction not verified. |
| R17 | Application route | Blocked | Earlier owner direct route opened; v1.8 screenshot shows unavailable route correctly labelled; availability and correctness for a broader cohort pending. |
| R18 | Email progress and no manual duplication | Blocked | Email-first policy present; full lifecycle and fallback runtime unproven. |
| R19 | Privacy / release review | Pass (limited) | Package-level static scan for known personal identifiers, private links and common secret patterns; manual review still recommended. |

Totals: 4 limited Pass, 2 owner-reported Accepted, 9 Blocked, 2 Not run, 2 recorded Fail. These are disjoint reporting categories; Accepted is not a full acceptance pass. No overall pass percentage is claimed. Counts reflect the 19 rows, not the 12 historical v1.6 cases.

## 4. Reproducible final tests

Use only consented accounts and isolated QA records. Record test ID, date/time, version hash, environment/capability, input, expected/observed result, evidence and limitation. Never submit a real application as QA or add synthetic signals to live learning.

| Gate | Procedure and acceptance criterion |
|---|---|
| Independent onboarding | Give a consenting tester only SKILL.md. Use their own career summary or a synthetic persona in a clean account. Confirm no inherited profile and useful first result or honest fallback. Test distinct career sectors and countries. |
| Reduced capability | Run without optional connectors/storage/rich UI, then without search. Verify manual links, typed actions and portable tracker; no fabricated jobs or claims of persistence. Distinguish instruction-constrained from truly unavailable tools. |
| Live links | Predeclare a sample of up to five verified recommendations. Open exact URL, compare employer/title/location/requisition and application route; record timestamp and closed/unavailable cases. Never submit. |
| Duplicate suppression | Run twice with same profile, bounded sources and overlapping window. Compare stable IDs and canonical URLs; previously seen unchanged roles must not be counted new. |
| Feedback | In isolated QA state, Save two roles, open Saved, switch modes, dismiss/undo and unsave. Verify every write and reread from a new session. Confirm application state unchanged. |
| Ranking | Use two distinct dismissals, repeated IDs, three distinct negatives, conflicting positives, cap and reset fixtures. Compare actual agent ranking with baseline. Do not publish synthetic records as real preferences. |
| Email and applications | In an authorised scope, classify alerts vs recruitment correspondence. Match explicit acknowledgement, screen, interview, next round, offer and rejection by role/requisition; ambiguous and unrelated controls must not change status. Verify incremental checkpoint and pagination. |
| Scheduled run and Hub | Observe actual post-upgrade run and connector outcomes; verify tracker and dashboard write/read-back and timestamp. Confirm no duplicate tasks and no unsupported claims. |
| Responsive UI | Inspect desktop and phone; exactly two main tabs; one role in Focus; apply and feedback controls reachable; identical feedback button geometry before/after toggle. If host limits layout, record fallback rather than passing viewport fit. |
| Release privacy | Inspect every distributed file, archive contents and metadata; remove private links, personal details, tokens and task IDs. Obtain consent for any public screenshots and choose licensing terms. |

## 5. Metrics and decision

For each real evaluation record numerators/denominators and time window: verified-open rate among checked verified recommendations; eligible match rate among audited recommendations; known duplicate rate among displayed new jobs; successful source retrievals among attempted sources; persistence successes among attempted writes; and explicitly rated distinct jobs for feedback metrics. Report time to first value and onboarding turns for independent testers. No baseline comparison or statistically valid conversion/precision/recall estimate is available. Do not infer performance from a zero denominator.

Public launch requires at least one independent clean-start test and one reduced-capability test, material blockers resolved or clearly disclosed, and a separate decision on licensing. Owner UX acceptance supports freezing the design, not declaring the whole product production-ready. A controlled private beta remains appropriate. This package has not been publicly uploaded.

## 27 November — feedback incident and hotfix

Owner reported receiving the daily scheduled report and clicking Save. A follow-up request appeared but the original count stayed unchanged. Direct inspection of the private tracker and dashboard found no saved event. The owner-reported intent was recovered in the existing log; read-back and refreshed dashboard confirmed one saved opportunity. This validates manual recovery, not the original button path. Both existing task prompts were updated in place and read back, with schedules and enabled state unchanged. No identifiers or private evidence are included here. The new instruction contract is not runtime validated. Retest a real consented action, local pending state, durable write/read-back, refreshed panel, next-run hydration and duplicate-click/undo handling. Public beta may disclose this limitation; do not claim fully validated continuous feedback.
