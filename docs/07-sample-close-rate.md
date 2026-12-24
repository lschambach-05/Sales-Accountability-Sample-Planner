# 7. Sample close rate (plan, to build January 2027)

Decided with Lynwood, December 24, 2026. Not built yet: the app still uses "MFP new groups ÷ sales calls logged" and shows "-" under 20 calls.

## Why

The close rate should show how successful **samples** are. MFP new groups also include call-ins, referrals and office calls, so "all new groups ÷ sales calls" overstates it. MFP's activity sample log records each sample, so the rate can come entirely from MFP.

## Rules

- **A sample** = one visit (same date, group and salesperson) in MFP's sample log (Analytics → Reports → Export Sample Log, vendor Country Maid) with Sample Type **Sales Call, Drop Off or Gate Keeper** and **1 sample or less** in total (half samples count). More than 1 is extras for something else. Presentation, Kick-Off and Gift At Delivery are not samples (they happen once a group is set up).
- **Only prospects:** leave out samples to groups that ran a fundraiser in the 12 months before, or already had a booking in place.
- **Booked from a sample** = the group has a non-canceled fundraiser with **Booked On** after the sample and **within 12 months**. 12 months because over a third of 2025's sample-to-booking cases took more than 4 months.
- **Close rate** = groups booked from a sample ÷ samples, measured on samples old enough to have played out (at least 6 months).
- Samples are credited to the **salesperson** on the sample (the log gives full names: Ben Rosborough = BPR, Keegan Schambach = KJS, Kal-El Parra = KJP, Jason Klemm = JMK, Jim Knobloch = JK).
- **Team planning rate: 4.8%** (about 1 new group per 21 samples): BPR, JMK, KJP and KJS combined, samples January 2025 – June 2026. Reps with enough history (about 150 samples) can plan on their own rate; others use the team rate. Re-check each June. Per-rep figures are kept out of this repository.

## Share of new groups from samples

Not every new group comes from a sample (call-ins, referrals, office follow-ups, lapsed groups returning). New groups booked in 2026 with a sample logged in the 12 months before: 27% (1-sample visits) to 35% (any sample visit except Kick-Off and Gift) company-wide. 2025 reads lower only because the sample log starts January 2025. **Planning share: 35%**, saved by the app in the plan's hidden "% of New Groups from In-Person" field. With the 10% cushion kept, samples needed = new groups × 35% ÷ 4.8% × 1.1, which for a typical plan fits the **40 sample days** (Sales Days Goal, 2027 Spring) at up to about 12 samples a day. Re-check both each June.

## Known limits

- **Logging is uneven** between reps; a rep who logs only some samples can look better than they are. Managers should expect every sample to be logged in MFP.
- **The sample log has group names, not Group IDs**, so matching to bookings is by name; a sample on "the school" and a booking under "its PTO" won't connect, which reads slightly low. MFP activities do carry the Group ID if exact matching is needed later.

## What to build

1. **Weekly pull:** add the sample log (and Booked On on fundraisers) to the MFP pull and to `tools/mfp_nightly.py`.
2. **Calculation:** per rep, samples taken this season, and the 12-month sample close rate.
3. **Rep Baselines:** new columns, e.g. MFP Samples to Date, MFP Sample Close % (and Plan Sample Close %, pre-filled with the rep's own rate or 4.8%).
4. **My Plan:** subtract new groups already booked this season (from MFP) before working out samples still needed; "Sales Call Close %" becomes **Sample Close %**; **Samples Needed** = New Groups Needed ÷ Sample Close %.
5. **Home and Team:** samples taken vs needed, and the sample close rate vs plan. Reps keep logging sales calls on sample days in the app for activity.
