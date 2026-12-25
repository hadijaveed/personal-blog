---
authors:
  - hjaveed
hide:
  - toc
date: 2026-12-25
readtime: 12
slug: bcda-claims-api-engineers-field-guide
comments: true
---

# CMS BCDA: An Engineer's Field Guide

When I wrote the [ACCESS field guide](cms-access-infrastructure.md) in September, BCDA got a few sentences near the end. It was the thing you could ask CMS for later. We turned it on in production this month, and I undersold it. If you're an ACCESS participant, this API is worth turning on early.

Some context if you're new to this. An [ACCESS participant](https://www.cms.gov/priorities/innovation/innovation-models/access){:target="_blank"} is an organization CMS has approved to enroll Medicare patients in the ACCESS model, manage a chronic condition with them for twelve months, and get paid on outcomes. [BCDA](https://bcda.cms.gov/){:target="_blank"} is the Beneficiary Claims Data API. For a participant it returns the Medicare Part A, B and D claims of the patients aligned to you, which the [RFA](https://www.cms.gov/priorities/innovation/files/access-rfa.pdf#page=34){:target="_blank"} spells out.

So you enroll a patient, CMS aligns them, and you can see what Medicare paid for that person before the alignment date and after it. That's a closed loop, and it's a piece of value-based care a company our size doesn't usually get handed. CMS is evaluating the model on quality and on reduced Medicare spending, so you're looking at the same number they are.

I'm very excited about this. I also don't want to oversell it. There's still a lot of work to get ACCESS working at the point of care, and claims don't do that work for you. But this is the first time I've had the payer's view and the care program in the same stack.

If you're not the one building it, the short version:

- The API is small, though v3 has a few real gotchas around early claims, filtering and identity matching.
- Claims trail care by a week or more, so they don't replace real-time ADT or HIE alerts. What they give you is completeness: outside care, Part D meds, coverage changes and the spend number CMS grades you on.
- The files are large and they're PHI. Stream them into blob storage, keep them untouched, and build everything else from there.
- Raw claims mean very little to a care team or an AI coach. Most of the value is in how you aggregate them and what you put on the screen.

<!-- more -->

![The loop ACCESS opens up: enroll and align, deliver care for twelve months, claims arrive through BCDA, compare spend before and after, then adjust the care](../assets/diagrams/bcda-closed-loop.png)

Everything below is BCDA v3, which [launched in July](https://bcda.cms.gov/about/introducing-v3.html){:target="_blank"} and is the version ACCESS participants use. v1 and v2 go away in July 2027.

## What comes back

An export is a set of NDJSON files, one FHIR resource per line, in three types.

| File | One line per | What we read from it |
| --- | --- | --- |
| `Patient` | beneficiary | Medicare ID (current and past), birth date, death date |
| `Coverage` | coverage record | Part A, B, D or dual, status, dates |
| `ExplanationOfBenefit` | claim | who billed, when, diagnoses, procedures, line items, what Medicare paid |

The `ExplanationOfBenefit` files are where most of the engineering work lives. Hospital stays, ER visits, office visits, imaging, injections, therapy, equipment and prescriptions all arrive as the same resource. Each EOB carries `meta.tag` values for the CMS source system (`SharedSystem`, `NationalClaimsHistory`, `DDPS`) and whether it's final action (`FinalAction`). Partially adjudicated claims from `SharedSystem` arrive first and can carry provisional amounts, then the final `NationalClaimsHistory` claim replaces them later. Only count dollars on final-action claims.

Two non-obvious FHIR details worth knowing up front: prior authorizations also arrive inside `ExplanationOfBenefit` (marked with `use: "preauthorization"` or the PDex prior-authorization profile), so filter them out before they land in your claims table. And `Patient` records carry multiple historical MBIs, so match on MBI with a date-of-birth guard rather than trusting a bare identifier lookup.

`Patient` and `Coverage` are easy to overlook, and they turn out to be operational safety rails, not just billing tables. When CMS sends a `deceasedDateTime`, we pause texts, calls and reminders right away so nobody ever messages a deceased patient's family. And `Coverage` flags when someone switches to Medicare Advantage, enters hospice or loses Part A or B, before a care team spends months on a patient who no longer qualifies.

A few real limits to design around from day one:

**It trails the care, so draw the line against ADTs.** CMS's [FAQ](https://bcda.cms.gov/support/faqs.html){:target="_blank"} puts partially adjudicated claims at 2 to 4 days after submission and adjudicated claims at up to 7. Another CMS page says 14. Then add however long the provider took to submit. That's what we're seeing in the data too: on our last pull the newest partial claim was for a visit three days earlier, the newest final claim was about two and a half weeks old, and a given week of care only looked mostly complete about three weeks later. That means BCDA isn't a replacement for ADT or HIE feeds when you need a 48-hour post-ER call. ADTs win on speed. BCDA wins on completeness: care outside your network, therapy billed somewhere else, Part D fills and total Medicare spend.

**It's codes and dollars, with real blind spots.** There are no clinical notes, no lab values and no imaging reports. Substance use disorder claims are [left out](https://bcda.cms.gov/bcda-data.html){:target="_blank"}, and so are patients who opted out of data sharing.

**A new patient comes with history, after a wait.** When someone is newly aligned, the next export includes their past claims, not only the new ones. That's what makes "before" possible. They don't show up right away though. BCDA calls alignment "attribution", and its [guide](https://bcda.cms.gov/guide.html){:target="_blank"} says that list is refreshed about once a month, so someone you aligned last week may not be in the export yet. That misses much of the highest-risk onboarding month, so your first-30-day care plan still has to lean on intake and HIE records.

## How to pull it

![One export, start to finish: get a token, ask for an export, poll until ready, stream each file straight into blob storage, then hash and count each file before loading](../assets/diagrams/bcda-export-steps.png)

It's the standard FHIR bulk export pattern (swap `sandbox.bcda.cms.gov` for `api.bcda.cms.gov` in production):

```bash
# 1. token, good for 20 minutes
curl -s -X POST https://sandbox.bcda.cms.gov/auth/token \
  -u "$CLIENT_ID:$CLIENT_SECRET" -H "Accept: application/json"

# 2. kick off. Use --data-urlencode for _since (it contains +00:00),
#    and pass all three System-Type tags if you want early claims too.
SYS="https://bluebutton.cms.gov/fhir/CodeSystem/System-Type"
curl -si --get "https://sandbox.bcda.cms.gov/api/v3/Group/all/\$export" \
  --data-urlencode "_type=Patient,Coverage,ExplanationOfBenefit" \
  --data-urlencode "_since=$LAST_TRANSACTION_TIME" \
  --data-urlencode "_typeFilter=ExplanationOfBenefit?_tag=$SYS|SharedSystem,$SYS|NationalClaimsHistory,$SYS|DDPS" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/fhir+json" -H "Prefer: respond-async"

# 3. poll the Content-Location job URL: 202 with X-Progress, then 200 with file URLs
# 4. GET each file URL with the bearer token. It's NDJSON, and it can be big
```

Four gotchas matter more than the rest of the docs:

- **Ask for early claims explicitly.** Without a `System-Type` `_typeFilter`, BCDA v3 defaults to final claims only (`NationalClaimsHistory` and `DDPS`). Pass only `SharedSystem` and you drop the final claims. List all three if you want both.
- **URL-encode `_since`, and advance it only after the run finishes.** The finished job returns a `transactionTime` with `+00:00` at the end; passing it raw turns `+` into a space and breaks the request. Pass it encoded as `_since` next time, which is what the [docs suggest](https://bcda.cms.gov/api-documentation/filter-claims-data.html){:target="_blank"}, and only move your cursor forward once the whole run succeeds.
- **Pull daily, and run a monthly full pull as mark-and-sweep.** `_since` already returns full history for newly attributed patients, so you don't run a monthly full pull to catch new enrollees. You run it to catch what disappeared: voided or withdrawn claims and patients whose feed stopped.
- **Download right away.** [Files expire after 24 hours](https://bcda.cms.gov/api-documentation/access-claims-data.html){:target="_blank"}, and a [20-minute token](https://bcda.cms.gov/api-documentation/get-a-bearer-token.html){:target="_blank"} will expire mid-download on big exports unless your client refreshes proactively.

The operational boilerplate is straightforward: credentials rotate every 90 days, production requires registered static egress IPs, and CMS runs a [yearly update window in January](https://bcda.cms.gov/announcements/bcda-data-limited-in-jan-2027-for-yearly-updates){:target="_blank"} where `/Group/all` returns `404` while `/Group/runout/$export` still serves prior-year runout claims.

## Build it around a warehouse

![Build it around the warehouse: CMS BCDA feeds raw files in S3 or any blob storage, which load into a warehouse holding every claim, which hands a few numbers per patient to the care team and agent and feeds analytics](../assets/diagrams/bcda-pipeline.png)

A full history is big. Our first pull came to roughly 20 MB of NDJSON per patient, with single files over a gigabyte. A thousand patients is on the order of 20 GB before you've loaded anything, and it grows with every pull. That's warehouse-sized data, and I'd treat it that way from the start.

Land the raw files first. Stream each file straight into blob storage as it downloads, one folder per export, never overwritten. S3, GCS, a warehouse stage, it doesn't matter. That's your immutable record of what CMS sent.

Then load every claim into the warehouse, one row per claim and one per line item, with the source system and final-action tags preserved. This is where you ask questions across patients, clinics and months.

The product itself only needs a few numbers. The app reads a small summary per patient, not the raw claims. When your classification rules change, you rebuild the summaries from the warehouse. You don't go back to CMS for history.

Where we are, honestly: we started by loading claims into our application database, because that was the fastest way to get a screen in front of care teams. It works at our size. The warehouse is where this is going, and it's where I'd start if I were doing it again.

All of this is PHI for every aligned patient. Encrypt it, scope every query to the clinic that owns the patient, and log who opened what.

## Raw claims don't mean much on their own

A claim is a billing record. One knee replacement shows up as a hospital claim, a surgeon's claim, an anesthesia claim, imaging, therapy and a few prescriptions, and some of those arrive twice, once as an early `SharedSystem` copy and once as the final `NationalClaimsHistory` claim. Nobody on a care team can read that, and they shouldn't have to.

The data only makes sense once it's deduplicated and grouped properly, and that's most of the work. Two examples from ours.

Money has to be counted once. Early copies can carry provisional amounts and tell you something happened, and they're useful for surfacing alerts early. Only the final-action claim belongs in a dollar total, and when the final version arrives it has to cleanly supersede its pending twin so you don't double-count the spend or fire the same alert twice.

And the grouping has to match how a clinician thinks. Our first version put every hospital outpatient claim that wasn't ER, surgery, therapy or imaging under office visits, and a large share of the dollars in that row turned out to be infusion drugs. The total was right and the picture was wrong.

## What to put on the screen

This is the part I care about most, and where I'd spend the time. The rule we use: design around the decision someone has to make and the dollars involved, not around charts of data.

Here's a rough mockup of a patient view. It isn't our screen and the numbers are made up, but it has the ideas I'd keep.

![A rough mockup of the patient view: a claims complete-through date at the top, spend per month before and since joining, spend by kind of care, an ER visit at another hospital two weeks ago with a call button, and a note that tapping a number shows its claims](../assets/diagrams/bcda-patient-screen.png)

From the top:

1. **Separate "last pulled" from "complete through."** Show the date through which final claims are actually complete, not just when the cron last ran, and give "CMS hasn't sent this patient yet" its own state. An empty screen reads as "nothing happened", and a missing claim never means that.
2. **Show spend before and since joining, and be honest about the noise.** Spend per month in the twelve months before alignment and spend per month since, both all-cause and for the condition you treat, is the first thing anyone asks for. Still, single-patient before-and-after PMPM is noisy: patients often enroll during a flare, one surgery swamps a twelve-month average, and drawing a sharp border around "condition-specific" spend is messy. Treat the patient-level delta as context for a care manager; real program evaluation lives at the cohort level and in concrete utilization events.
3. **Kinds of care, in a clinician's words.** ER, hospital stays, surgery, imaging, therapy, injections, drugs, equipment. No claim types, no revenue codes, nothing a nurse would have to look up.
4. **Care that happened elsewhere, and coverage changes.** This is what claims add that your chart can't: the ER visit two towns over, therapy billed by another provider, a surgery nobody told you about, or a patient who moved to Medicare Advantage or hospice. Don't bury those on a dashboard. Route actionable items into the queue the team already works (and auto-pause outreach the moment a death date lands), while letting ADT feeds handle time-critical 48-hour ER follow-ups.
5. **Every number should drill down to the claims and raw CMS lines behind it.** Nobody trusts a spend figure they can't verify.

Two more ideas don't fit on one patient's screen.

The clinic view should answer one question: where's the spend going? By kind of care and by patient, so whoever runs the practice can see where to act.

And the care agent should get a plain-English brief, not the claims. A patient-facing care coach doesn't need billing codes, provider names or dollars any more than a patient wants to hear about them. Care teams see dollars, eligibility flags and raw drill-downs; the agent gets a handful of plain-English event lines (what happened, when, which body part, and whether it's still pending). That's enough for the coach to tailor the plan, notice when a patient sought care elsewhere and send the referring clinician an update they didn't already have.

Most of this is live for our care teams today, in a different shape. Wiring the agent brief into the coach is what's next.

## Where that leaves me

Pulling the files is the easy part. What decides whether any of this helps a patient is what the care team and the care coach see, and whether they can act on it.

That's why I'm excited. ACCESS pays for outcomes, and now the same team that enrolls the patient and delivers the care can see the claims history, the coverage changes and the spend on both sides of the alignment date, then adjust. We've had it on for days, not months, so I don't have results to show yet. I'll write those up when I do.

If you're pulling BCDA as an ACCESS participant, I'd love to compare notes.
