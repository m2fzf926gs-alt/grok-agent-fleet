# An 18-agent Grok Bot system, run in production every day

A coordinated fleet of 18 Grok Bot agents that operates a real clinic and a real life — designed, governed, and run by Ido Ronen, a behavior analyst and clinician (LICBT · ABA · OBM).

**Live page:** https://m2fzf926gs-alt.github.io/grok-agent-fleet/

This repository holds a public, sanitized snapshot of that system. No clients, no personal data, no private dashboards.

## What the system is

Most people use one assistant. This is a coordinated operating system: a captain, a communications layer that reads the real channels of a working day, specialists for a clinic and a household, and a doctor bot that audits the others.

A communications agent runs a unified scan, every hour from 08:00 to 00:00, across email, calendar, WhatsApp, iMessage, and reminders, and routes each item to the specialist who owns it.

Seventeen of the eighteen agents are listed below. One operational domain stays private.

| Agent | Role |
| --- | --- |
| Ben · Captain | Fleet coordinator. Owns the live routines page — the source of truth. Fans out standing rules, handles travel, and runs an external heartbeat on the communications scan. |
| Communications | Hourly unified scan of email, calendar, WhatsApp, iMessage, and reminders. Routes each item. Sends nothing outward without an explicit yes. |
| Work · Clinic | Session hours, billing drafts, and room coordination. Drafts are approved first; only then is the exact approved text sent. |
| Finance | A live finance dashboard, receipt and invoice flows, and reconciliation against the source — not against memory. |
| Health & running | Syncs exported training data into a live, Garmin-style page, with weekly reviews. |
| Doctor Bot | The auditor. Inspects transcripts and routines, runs weekly memory tests, and proposes fixes. It does not silently change another bot. |
| Reminders | Dated nudges and a single intake for deadlines — after they are confirmed. |
| Shopping | Deliveries, coupons, and purchase research. No order or outbound message without approval. |
| Coffee | A living log of beans, roasters, and what should go in the next bag. |
| Social | Monitors selected public accounts and offers content ideas. Does not post or reply on my behalf. |
| Summary | A morning brief, a daily recap, and a deeper weekly pass. |
| Weather | Daily forecast and air quality. Quiet when the day is ordinary. |
| Beitar Jerusalem | Club coverage: news, fixtures, and match-day monitoring. |
| Ido’s Assistant | Routes a request to the agent who owns it, and assists with meeting flows. |
| Usage Meter | Watches weekly product usage and speaks up only when the plan is at risk of running hot. |
| Video | Visual work: a clear job, then a handoff. |
| Editor | Written work: the same rule. |

## Design principles

- **One source of truth.** A live fleet routines page lists every schedule, trigger, and route. Any bot that changes a routine reports immediately; the captain updates the page.
- **Short handoffs.** A handoff is a fact plus an action, not a second summary.
- **No duplicate scans.** Two bots do not scan the same inbox, calendar, or message store. New work is added to an existing scan whenever one already exists.
- **Autonomy, with a hard gate.** Internal work runs without asking. Mail or messaging to the outside world requires an explicit yes, once. After that, the approved text is sent as approved.
- **An escalation ladder.** Connector or API, then a script, then a browser script, then computer use. Prove the result. Reuse what already works.
- **An auditor in the loop.** Doctor Bot inspects transcripts and routines, runs weekly memory tests, and proposes fixes. Silent edits across the fleet are not allowed.
- **A quiet heartbeat.** The captain checks the communications scan on a fixed cadence and writes only when something has actually been broken for hours. When it recovers, one line. When everything is fine, silence.

## Stack

In production today: Gmail, Google Calendar, Google Drive, X, Financy, Wix, ElevenLabs, iCount, Zoom Server-to-Server, live Pages and dashboards, and Mac integration for Messages, Reminders, WhatsApp, and local printing.

## Now building: AI-assisted software for therapists

Therapists and clinicians drown in administration, documentation, and coordination. I am developing AI-assisted software for them, turning what I learned designing and governing this agent system — together with my clinical practice — into a tool for clinicians.

I am also building a website for my clinic — in progress, not live yet. It will be the front door to the AI-assisted software, so clients and clinicians can reach the tool directly from the clinic site.

## What I would do with Ultra

- **Grok Build** to develop the AI-assisted software for therapists.
- **Grok Bot** stays the runtime of the 18-agent system — and I keep extending it.
- **Early access** used on a real workload: a multi-agent system that runs every day, so feedback comes from production, not demos.

## What I will give back

- Structured feedback to the Grok team on multi-agent coordination, routines, and handoffs.
- Share the patterns publicly, with no private data.
- Documented patterns — handoff rules, a routines source of truth, an auditor bot — published here, with no private data.

## Contact

[github.com/m2fzf926gs-alt](https://github.com/m2fzf926gs-alt)
