---
authors:
  - hjaveed
hide:
  - toc
date: 2026-10-29
readtime: 5
slug: cms-access-msk-two-months-in
comments: true
draft: true
---

# ACCESS MSK, Two Months In

We've been running the MSK track of CMS ACCESS since our first patients aligned in late summer. I wrote about [why referrals are the hard part](cms-access-referrals.md) and [the APIs underneath it](cms-access-infrastructure.md). This one is shorter. It's the list I'd hand to a team starting the MSK track, or to a practice deciding whether to join.

Most of it isn't about AI. It's about timing, texting and the clinic.

<!-- more -->

## Getting patients in

**Recent beats big.** Our first rosters went back months, and patients discharged in January had moved on. Patients discharged in the last month or two still remember the surgery, and they answer. We now ask clinics for the newest discharges first.

**Wait about two weeks.** The first week after discharge is already full of surveys and satisfaction texts from other vendors. Our message got lost in that pile. Around two weeks out, it gets read.

**Check delivery before you rewrite the copy.** At one site almost nobody signed up, and we spent days on the wording. The real problem was that the texts weren't arriving, because iPhones were filtering them as spam. A callback number that didn't match the sending number, and words like "free", were the likely triggers. Plainer copy and a single number fixed most of it.

**Lead with the clinic.** Patients answer the name they know. When our first text came from a company they'd never heard of, some of them called the clinic to ask "is this you guys?" Now the invite leads with the clinic and the therapist, and then introduces KIMI, our care coach. A postcard from the clinic goes out before the first text too, because for this group paper still feels real.

## Keeping them for twelve months

**They text. They don't open the app.** We built an app with exercise videos and progress tracking. Patients used SMS. So the exercises and videos go out by text now.

**We texted too much.** One rule, ask again if there's no pain score for two days, sent most of our automated nudges. Patients got tired of it. We capped it at a few texts a week, sent at the time each patient picked, and stopped asking for pain every day. Replies per text roughly tripled.

**Make the exercises easier than you think.** The most common complaint wasn't the texts. It was exercises that felt too hard, or needed equipment people didn't have. Chair and standing versions, and letting KIMI swap an exercise when someone asks, did more than any reminder.

**When the pain goes away, they stop.** A few weeks after surgery a lot of patients feel fine and would rather get on with their lives. That's a good outcome. So instead of pushing harder, we built a gentler exit: fewer texts, easier exercises, and a card to the care team after a couple of step-downs.

**Opt-outs rarely look like STOP.** Patients write "please don't text me anymore" or "I'm done with this." A keyword list misses those. Treat every free-text reply as a possible opt-out, and when it is one, stop right away.

## Measuring outcomes

**Short forms get answered.** The MSK track asks for PROMIS Physical Function and Pain Interference. Kept to a handful of questions each, most of our patients complete them.

**The test environment checks format, not math.** Our PROMIS score tables were off by several points, and CMS's test environment accepted the reports anyway. It validates the packet, not the score. We caught it by checking our tables against the official scoring manual. Do that before your first real report.

**Count from the alignment date.** Build your timeline and your billing from the day a patient is aligned, not the day they enrolled with you. Anything before alignment sits outside the model.

## The clinic side

**Co-management takes about five minutes a patient. Getting to those five minutes takes weeks.** The first reaction from clinic staff was "I don't have time for this." What helped was a named co-manager, a short weekly block for sign-offs, and starting with a small group. The revenue cycle team matters more than anyone else in the building.

**The EHR is the bottleneck.** Most clinic EHRs weren't built for a new G-code and a quarterly note that happens without a visit. For now, notes get copied in by hand. We're building a browser agent that fills in the note in the clinic's EHR and stops before anyone signs.

**Licenses follow the patient.** Whoever signs has to be licensed in the patient's state. Check that before go-live, not after a note sits unsigned for a week.

## What I'd tell the next team

Spend less time on the model and more on the parts that look boring: whose name is on the text, when it arrives, whether it arrives at all, and who at the clinic signs. Our coach got better every week, but the biggest jumps came from timing, tone and the clinic.

If you're running the MSK track too, I'd love to compare notes.
