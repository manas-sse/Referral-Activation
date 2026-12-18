# Decisions

Every choice that shaped this project, why it was made, and what it cost or
bought. Newest concerns last. `docs/DEFINITIONS.md` says *what* each metric is;
this says *why* it is that and not something else.

A decision here is settled. Reopening one is fine, but do it knowingly — most
of these were made against a measured alternative, and the number is recorded.

---

## 1. Hosting and secrecy

**Static site on GitHub Pages, data baked by GitHub Actions.**
Considered: a live connection from the browser to Metabase. Rejected outright —
a static page cannot hold a secret, so any key it used to call Metabase would be
visible in DevTools. The key lives in GitHub Secrets, the Action queries
Metabase, and only derived JSON is published.

**Everything is computed in the browser from one row set.**
Considered: precomputing each cut server-side. Rejected — separate precomputed
cuts drift apart silently. At ~53k customers the whole filter-and-aggregate pass
is a few milliseconds, so there is no reason to pay for that risk. Every tab
goes through one `statsFor()` in `web/js/data.js`.

**Two privacy tiers, `public` and `gated`.**
GitHub Pages is world-readable **even from a private repo**. The published build
is `public` and the workflow refuses to deploy anything else, and separately
refuses if a blocked column appears in the payload.

---

## 2. The two identity exceptions

Both were put to the owner explicitly and both were chosen with the trade-off
stated.

**`sc_name` ships publicly** (Sep 2026). The City Deep Dive filters and ranks
Solar Consultants by name; without it that view does nothing. `sc_email` stays
gated — a name is not a contactable identifier.

**`lead_id` ships publicly** (Nov 2026). Before this, a drill-down file had *no
customer identifier at all* — Cluster, Channel, City, State, SC Name, then
activation fields — so Sales could not act on it. Lead IDs are short and
sequential (`RUP9971`), so publishing them makes them enumerable: anyone with
the URL can read off a lead's install month, cluster and referral behaviour.
No name, phone or address goes with them.

Still blocked, and must stay blocked: `install_id` (SSEID), `customer_name`,
`sc_email`, `installation_champion`, `installation_champion_email`.

The alternative offered both times was the domain-restricted Google Sheet
(§8) or Cloudflare Access. Neither was taken.

---

## 3. What counts as an installation

**`usertasks` task-039A completion, not `project.installation_date`.**
The two agree within 0.1% (46,815 vs 46,780 over a 24-month window), but 039A is
the reconciled definition and matches Metabase card 1466. `usertasks` has no
sseid, so it joins on `project._id`.

**The base is one row per customer, cohorted on their first installation.**
Referrals attach to `prospectId`, not to an SSEID, so counting at project grain
would double-count anyone with two projects.

---

## 4. Sub-Channel

Six buckets, from `referrers.referrer_role` and `utm_campaign`:

| Bucket | Rule |
|---|---|
| Sales | role ∈ Solar Consultant / LRM / Pre sales Team / SC - Referral Calling |
| CApp | role = Customer **and** `utm_campaign` = `customer_app` |
| Online | role = Customer **and** campaign-driven, `utm_campaign` ≠ `customer_app` |
| BTL | role = BTL |
| Ops/AMC | role ∈ CDM / NPS Sweep Team / Ops(…) — three different spellings exist |
| Others | everything else |

**Online was redefined once.** The original spec was "role = Customer and
`utm_campaign` ≠ `customer_app`", which resolved to **zero** customers. The real
population turned out to be campaign-driven self-serve across 499 campaigns, and
Online was rerouted there with the owner's approval.

**`referrer_email` adds nothing** — it is 100% collinear with `referrer_role`.
Checked, then dropped.

---

## 5. The activation window

**−3 to +90 days from installation**, with referrals before the window start
treated as a **blindspot** and excluded from every activation metric. Deep
pre-installation referrals predate the customer having a working system and
carry too much noise to attribute.

**The window is configurable in the browser** (Sep 2026), not baked into the
build. The ETL ships every referral's day-offset from its own customer's
installation — ~56k offsets, CSR-style, ~0.4 MB on a ~9 MB payload — and the
dashboard re-derives activation, leads, orders, the Sub-Channel split and the
sub-window buckets for whatever range is picked. The active window is stamped in
the top bar and written as the first line of every CSV, because it changes what
every number on the page means.

> ### −3 to +90 has never meant −3 to +90
>
> `assign_timing_bucket` caps the **last sub-window at commissioning**, and
> because the sub-windows tile the range, a referral landing after commissioning
> falls out of the window *entirely* — even though it sits inside +90. The real
> rule has always been **−3 to whichever of +90 and commissioning comes first**.
>
> It is not a rounding difference. Jun–Aug 2026 activation is **1,653 with the
> cap and 2,833 without — 71% higher**.
>
> This was found while making the window configurable, and **deliberately not
> changed**. The *Stop at commissioning* checkbox controls it and defaults
> **on**, so every published number is unchanged — verified byte-identical to
> the ETL at the default window for activation, successful referrers, leads,
> orders, the Sub-Channel split and the window split. Switching it off makes the
> window mean literally what it says. That is a decision about what "activated"
> means, which is why it is a separate control from the day range.

**97.6% of activation lands by day 30.** The back two-thirds of the +90 window
contributes 2.3%. The window was left at +90 anyway — it costs nothing and
avoids a definitional change — but anyone proposing to narrow it has the
evidence.

---

## 6. IDV

**IDV is a reconnection meeting**, not its own table:
`meeting_metrics_history` where `meeting_type = 'reconnection_meeting'`, one row
per SSEID chosen by latest `updatedAt`, joined on SSEID. **No date window.**

**Derived exactly as Metabase card 5318**, deliberately, so the dashboard and
the card the team reads agree. Two known flaws were inherited rather than fixed,
because fixing either would break that agreement:

- *"Most recently updated" is not "the one that was done."* A reschedule or a
  comment can promote an empty row over a completed one. Across all 10,241
  SSEIDs it reports no done date for ~670 that **do** have a completed meeting.
  On recent installs the cost is small (12 of 401 in September).
- *No date window.* About a fifth of counted meetings sit outside ±3 days of the
  installation, so the counts are slightly broader than "installation day" read
  literally.

Picking the meeting **nearest the installation date** would be the honest rule.
Change it and card 5318 together, or not at all.

Rejected alternatives, with numbers: `usertasks` key `SC_IDV_01` "Installation
Day Visit" had **45 rows in total**; `meeting_type = 'site_visit'` covered 1,611
SSEIDs against reconnection's 14,273; `public.user_slots_visits_visits` is
**dead** — nothing at all in 2026.

**It really is an installation-day activity**, by measurement rather than name:
of completed meetings against September installs, **35.5%** land on the
installation date itself, 28.7% the day before, **79.7%** within ±3 days.

---

## 7. Cx Recommended stays a placeholder

Renders as `—`, never `0`. "We have no source" and "we did none" are different
statements and a zero asserts the wrong one.

Explored and not wired: `public.new_nps_response_live`, question
`how_likely_are_you_to_recommend_solarsquare_to_a_friend_or_coll`, 0–10, joined
on `sse_id`. ~8.1% of the base had answered; 91.5% of those scored 9–10 — so the
drop at this stage would be **reach, not reluctance**, and presenting it without
that context would mislead.

---

## 8. Channel

**`lead.is_inside_sales`** on the customer's own lead → `Field Sales` /
`Inside Sales`, with an All/Field/Inside switch in the filter bar.

**Field + Inside deliberately does not equal All.** The flag is NULL on installs
predating it — 12,223 across the 24-month base, though under 3.3% of any 2026
month and 0.8% in September. Those customers appear only under *All*, so neither
named option claims a customer nobody classified.

Note this is **not** in card 5318, which carries no channel column at all.
`is_inside_sales` is simply the field in `lead` that draws the distinction.

---

## 9. The dashboard itself

**Four tabs**, arrived at by removing more than was added. An early six-cut
version was cut to three ("too much … which makes it confusing"), then rebuilt:

| Tab | Answers |
|---|---|
| Referrer Activation | per-cluster activation in the window, India total, click any number to download those customers |
| City Deep Dive | one cluster, every metric, month by month, plus per-Solar-Consultant |
| MoM by Cluster | every cluster at once, seven metric groups, each unfolding into months |
| Activation Speed | when the first referral arrives — cumulative curve plus six day-buckets |

**The cumulative curve earns its place** because it is the only view that
compares cohorts fairly. Every other tab carries "recent months read low because
their window has not elapsed" as a caveat you cannot act on. On the curve you
read two lines off the same x: at day 30, June stood at **16.2%** and August at
**14.0%** — so August was genuinely behind, not merely young.

**MoM by Cluster was rebuilt once.** It shipped as two grids (customer
activation and lead activation) and was replaced by one configurable table with
a %/# switch, foldable columns and show/hide chips, at the owner's request.

**Copy is one faded line per card**, with the detail moved into a `title`
tooltip rather than deleted. The dashboard previously spent four or five lines
per card on explanation; the information is still a hover away.

---

## 10. Operational

**Google Sheets export, domain-restricted.** Built so the gated named-customer
list can reach Sales without putting SSEIDs on a public URL. The `sheet` job
builds `gated` separately, pushes to Google, then **deletes `web/data`** so that
build cannot reach the Pages artifact. Never switched on — see `HANDOVER.md` §8.

**Keyset pagination, not OFFSET.** `/api/dataset` caps at 2000 rows and the
export endpoints are WAF-blocked. OFFSET re-scans everything skipped on every
page, which goes quadratic, and silently drops or repeats rows if the data
shifts mid-extract.

**Transient warehouse failures are retried** (Dec 2026). The daily Action failed
on **9 of 30 runs**, always on the referrals extract, always the same step —
while the same SQL run again moments later succeeds. A 400 from `/api/dataset`
carrying `"status":"failed"` is the query dying, not a malformed request, so it
is now retried with 5/20/45-second jittered backoff instead of raising
immediately. The old 1-2-4s backoff was useless against a warehouse that had
just timed out.

**ECharts is vendored locally**, not loaded from a CDN — corporate networks
block CDNs, and cdnjs did not have the version originally pinned.
