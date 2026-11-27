# Career Radar v1.8.4

A personal career discovery skill for ChatGPT. Find relevant opportunities, understand your fit and decide what to apply for.

**Public Beta — v1.8.4.** The simplified scope removes Save and Not for me and automated behavioural learning after a cross-session storage access failure. No separate backend is installed. See [EVALUATION.md](EVALUATION.md) for evidence and limits.

## Try it in three steps
1. Download [SKILL.md](SKILL.md).
2. Upload it to a new ChatGPT conversation. A CV is optional; the skill can collect a career summary conversationally.
3. Send:

```text
Run Career Radar using the attached SKILL.md and guide me through the initial setup.
```

## What you get
Jobs opens first, with no overview above the cards; all aggregate metrics and search recap live in Summary. Each card separates Why you match (blue), Preparation (teal), and Development gap (amber) into compact labelled modules: recommendations from trusted job boards, recruiters and employer pages, with source evidence labels, estimated fit, match evidence, preparation gaps and a direct View & Apply route. Browse or Focus; Summary is available for progress and interviews. Revisit previous reports to find earlier jobs, or ask for accessible history; check availability before applying. Employer-site confirmation is optional; LinkedIn, SEEK and Indeed listings can qualify directly. Up to 10 strong new matches, never a quota. No automatic applications.

Tell ChatGPT your preferences directly, for example “Prioritise AI platform roles”, “Exclude early-stage startups”, or “Set my default page to Summary”. Changes persist only where the host can verify storage or task updates. No inferred behavioural preferences.

Optional authorised recruitment email and calendar provide discovery and application/interview evidence. Optional scheduling provides recurring search when supported and configured. My Career Hub and history require accessible storage; otherwise use prior reports or portable records. No connection required for core on-demand use; if search unavailable, provide actual job links/descriptions.

## Feedback and limitations
The old cross-session save issue is not fixed; those controls are removed from this release. Rich UI, source coverage, scheduling, email access, history and durable preferences vary by account/environment. Never supply passwords or secrets. No hidden telemetry. Voluntary repository feedback via [GitHub Issues](https://github.com/Suzie-Z/career_radar/issues) may report setup success, relevance, ease of use, seven-day return and improvements, without private data. Downloads are not activations or retention. No feedback form is connected.

## Files
- [SKILL.md](SKILL.md): standalone instructions
- [DESIGN.md](DESIGN.md): architecture and product decisions
- [EVALUATION.md](EVALUATION.md): observed evidence and pending tests
- [CHANGELOG.md](CHANGELOG.md): version history

Released under the [MIT License](LICENSE). Not affiliated with job boards or platform providers.
