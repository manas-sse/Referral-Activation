# Context

The business and warehouse knowledge this project was built on. None of it is
derivable from the code, and all of it was expensive to establish.

`DECISIONS.md` says why the project is shaped as it is. This says what is true
about the data it sits on.

---

## Who this is for

**SolarSquare**, Indian residential rooftop solar. The dashboard is a
stakeholder view, shared with Sales and Ops leadership. The question behind it:
**of the customers we install, how many go on to refer someone, who got them
there, and how quickly.**

"Referral" here is a customer naming a prospect. It becomes a `lead`, which may
become an order. A customer who refers is a **referrer**; one whose referral
became an order is a **successful referrer**.

Clusters are the operational accountability unit — roughly a city and its
surrounds. **44** appear in `project` all-time; a typical three-month window has
33–37 with installs in it. Nagpur, Pune, Lucknow, Kanpur, Bhopal, Jaipur and
Indore are the ones most often asked about.

---

## The warehouse

Metabase in front of a Postgres warehouse, **database id 2** ("SolarSquare"),
~1,200 tables in `public` and growing (829 in Sep 2026, 1,207 by Dec). Access is
a read-only API key.

> **Figures in this document are dated snapshots.** The warehouse moves. Where a
> number matters to a decision, re-run it rather than quoting from here — the
> shape and the direction are what this document is for.

**The key runs SQL but cannot read or run saved cards.** `/api/card/<id>` is
403. This came up twice — cards 5318 and 5537 both had to be pasted in by hand.
Budget for that.

### The tables that matter

| Table | Grain | Notes |
|---|---|---|
| `project` | one per installed project | `sseid`, `prospectId`, cluster, capacity. Every column is **varchar** — dates need an explicit cast, numerics a regex guard. |
| `lead` | ~1.05M rows | Many rows per `prospectId`; collapse before joining or referral counts fan out. Only ~6.9% carry an `sseid`. |
| `referrals` | one per referral | `referredBy` is the referrer, `prospectId` the person referred. |
| `usertasks` | one per task completion | Where installation lives (key `039A`). 3.8M completions in 2026. No `sseid` — joins on `project._id`. |
| `users` | staff | Solar Consultants and Installation Champions resolve here. |
| `meeting_metrics_history` | one per meeting | IDV lives here as `meeting_type = 'reconnection_meeting'`. |
| `freshdesk_ticket` | 382k rows (Sep 2026) | Customer escalations. **History starts 3 Feb 2026** — anything longer under-counts silently. |
| `city_state_cluster` | city → cluster lookup | Badly polluted; see below. |

### Milestone dates

| Milestone | Where |
|---|---|
| Order booked | `lead.order_closure_datetime` |
| HOTO (handover) | `lead.cx_approval_timestamp` |
| **Installation** | `usertasks` task-039A completion |
| Commissioning | `project.commissioning_date` |

Both HOTO join paths were checked against each other: **0 disagreements across
18,851 matches.**

---

## Data-quality facts

These are properties of the warehouse, not of this project. They will bite any
query, not just ours.

**`city_state_cluster` has 8,998 rows (of 19,364) where `cluster` is the literal
string `'None'`** — text, not NULL, so `COALESCE` slides straight past it. 347
cities affected. It also holds ~27 rows per city, so joining on city fans out
~27×. This is what makes Metabase card 5318's per-cluster numbers read lower
than ours; the customers are present, just mislabelled. Anything joining to this
table needs `WHERE cluster <> 'None'` and a dedupe.

**Three `public.referrals` columns have a trailing space** in their real names:
`"referrer_role "`, `"utm_campaign "`, `"referrer_email "`. Dropping it gives
"column does not exist".

**`public.user_slots_visits_visits` is dead** — 8,506 rows in 2023, 38,858 in
2024, 4,610 in 2025 and **nothing in 2026**. Visits moved to `usertasks`.

**`lead.sseid` and `project.sseid` agree** almost everywhere — 228 exceptions in
72,540 pairs (73 null, 155 genuinely different).

**9,549 projects have a blank `lead_id`** and are invisible to any query driving
`FROM lead`. Almost all are older than 2026.

**`severity_level` on Freshdesk tickets is an escalation ladder** whose floor is
`L1 - New Escalation` — 43,062 of 46,135 customer-linked tickets in a three-month
window sit at L1. At SolarSquare a customer ticket **is** an escalation; `L2
Repeat`, `L3 Founders`, `L4 Social Media`, `L5 Consumer Forum` and `Red Alert`
are the rungs above.

---

## Coverage you must know about

**IDV only ramped in September 2026.**

| Install month | Installs | IDV scheduled |
|---|---|---|
| Jan–Aug 2026 | ~2.2–3.7k / month | **3.1 – 8.6%** |
| **Sep 2026** | 3,319 | **65.8%** |

Near-zero IDV on older cohorts is **missing coverage, not missing visits** — and
the dashboard's default view is the last three *complete* months, where it reads
almost empty.

**Every reconnection meeting has a schedule date** — all 34,035 of them as of
18 Dec 2026, and the count of rows without one has been zero at every check. So
"IDV Scheduled" really means "a reconnection meeting exists for this SSEID".
Only completion goes unlogged.

**`meeting_done_date` capture is uneven by cluster.** Gurgaon and Delhi logged
**zero** completions on 205 scheduled meetings in September; Bhopal logged 55.8%.
**IDV Done is a floor, not a count, and is not comparable across clusters.**
There is no better completion signal in that table — `disposition_status` is
100% NULL, `auto_system_completed` is 0 everywhere, `ht_arrival_timestamp` is
sparser still.

**Inside Sales is ~10% of recent installs and growing** — 4.5% in January
against 9.6% in September.

---

## Findings worth keeping

Established during analysis, not visible in the dashboard.

**The 1,062 "installed but no HOTO" customers are legacy pre-system records.**
1,061 of them referred more than a year after installing and 1,048 have no
`lead_id`. They count as post-HOTO. Resolved, not an open question.

**Pre-HOTO referrers, 2026.** Share of unique referrers who had not yet reached
HOTO when they referred, excluding SPP and non-customers, counting "no HOTO and
not installed" as pre:

| | Apr | May | Jun | Jul | Aug | Sep* | YTD |
|---|---|---|---|---|---|---|---|
| All referrers | 26.1% | 24.6% | 21.7% | 23.9% | 23.9% | 21.2% | 28.9% |
| Successful referrers | 24.7% | 24.6% | 23.6% | 24.8% | 26.6% | 26.2% | 27.3% |

\* partial month. **Pre-HOTO referrals convert about as well as post-HOTO ones** —
the two series sit within a couple of points all year. If pre-HOTO referrals
were low-quality the successful share would sit clearly below. It does not.

**Where the first referral lands** (Jun–Aug 2026, 1,653 activated): 39.4% by
installation day itself, 80.8% by day 10, **97.6% by day 30**, 2.3% after.
Cluster shapes differ sharply — Bhopal puts 79% in the −3-to-0 bucket against
Nagpur's 24%. That is a difference in **when the referral is captured**, not how
many.

**Nagpur escalation 2×2** (10,559 customers, 24 Jun – 24 Sep): 1,795 referral
leads, 590 orders, 5,992 escalations from 2,954 customers. Active & escalated
450, lapsed & escalated 2,504, lapsed & clean 6,894, active & clean 711. Output
in `reports/nagpur_referral_escalation_2x2.xlsx`.

---

## How the owner works

Preferences established over the project, worth matching:

- **Numbers before prose.** Lead with the table, then explain it.
- **Say when something is a capture gap rather than a performance gap.** This
  came up repeatedly and mattered every time.
- **Flag the caveat even when it was not asked for** — partial months, uneven
  capture, definitions that do not mean what they say.
- Dashboard copy stays terse; detail belongs in a tooltip, not on the page.
- When a number is quoted, it gets verified against the warehouse first, and
  both numbers are shown if a derivation changed.
