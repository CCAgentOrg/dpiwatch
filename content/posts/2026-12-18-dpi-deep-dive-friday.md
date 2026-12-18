---
title: "DPI Deep Dive — Friday | December 18, 2026"
date: 2026-12-18T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Friday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Friday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Friday | December 18, 2026

**Focus Layer:** L5 — Sectoral Infrastructure: ABHA/ABDM, AgriStack, eCourts
**Coverage Period:** December 11–18, 2026

## Executive summary

The sectoral layer spent the week publishing its own arithmetic, and the arithmetic is awkward. On December 14 the Health Ministry's year-end release put ABDM at more than 98 crore ABHAs and 131 crore linked health records as of November 30 — and, three lines further down, Scan & Pay at 58 facilities and 63,820 transactions.[^1] That is the shape of the layer in one document: identities at population scale, record links at bulk-upload scale, transactions at pilot scale. Nine days before the December 31 order that makes an ABDM-enabled hospital system a condition of serving PM-JAY patients, the free alternative NHA offers small clinics, e-Sushrut Clinic, stood at 8,420 facilities and 45,098 linked records — about five records per facility.[^1][^2] Meanwhile the Farmer ID stopped being a registry and became a ration card for urea: on December 11 the Financial Express reported that in the fertiliser-sales pilots across 440 districts in 30 states, urea sales fell 21% and DAP 13% year on year, with ₹1,470 crore saved in Kharif 2026.[^3] And on December 12 the justice layer did in a day what its digital plumbing exists to make possible — 2.24 crore matters settled at the fourth National Lok Adalat, picked from long-pending lists on the National Judicial Data Grid, worth ₹6,171 crore.[^4][^5]

## Key developments

### 1. The year-end ledger: 98 crore identities, 131 crore links, 63,820 payments

The Ministry of Health's "Initiatives & Achievements – 2026", posted on December 14, is the most useful ABDM document of the year because it lists the small numbers beside the large ones.[^1] As of November 30: more than 98 crore ABHAs; more than 131 crore health records linked; 14.36 lakh professionals on the HPR; 6.25 lakh facilities on the HFR; 686 integrators. Then the operational rows. Scan & Register — the QR code that replaces the OPD registration counter — had issued 29.04 crore tokens across 34,555 facilities in 769 districts of 36 States and UTs. Scan & Pay, the payment half of the same journey, had been operationalised in 58 healthcare facilities, including 18 AIIMS, and recorded 63,820 transactions. The Digital Health Incentive Scheme had disbursed ₹156.19 crore — ₹129.24 crore to 7,254 facilities and ₹26.94 crore to 27 solution companies — against 30,509 registered facilities and 130 registered companies. e-Sushrut Clinic, the government's own HMIS for small clinics, had 8,420 facilities and 45,098 linked records.

Read the ratios. One hundred and thirty-one crore records against 98 crore accounts is 1.3 records per person: the registry is broad, the longitudinal history is one visit deep (our arithmetic). DHIS has reached 7,254 facilities, about 1.2% of those registered on the HFR (our arithmetic). e-Sushrut averages 5.4 records per onboarded facility — the software is installed, the record habit is not (our arithmetic). Scan & Register, at 29 crore tokens, is the one service in the stack that has genuinely crossed into routine use, and it crossed because it solves a queue rather than a claim.

The layer's direction of travel is visible elsewhere in the same release: a CDSS with 18 solution companies and 4.5 lakh transactions, an open-source voice-to-text tool for e-prescriptions, a Secure Data Environment built with IISc for de-identified PM-JAY data, and an AI-assisted sandbox for developers — a serious analytic layer built on records that, by the department's own count, are still thin per patient.[^1] The consumer question is not whether ABDM can host AI. It is whether the ABHA does anything at the counter: an identity that produces neither a shared discharge summary nor a payment is a number in a queue.

What would settle it: the share of ABHAs that are KYC-verified, by state and month; linked records per facility per month, not cumulative; and the Scan & Pay facility count published monthly rather than as a single year-end figure.

### 2. Nine days to the HMIS gate, and a state that photographs readiness

The NHA office memorandum S-12018/505/2026-NHA of October 12 requires every PM-JAY-empanelled public and private hospital to run an ABDM-enabled HMIS by December 31 to keep serving scheme patients.[^2] As of December 2026, 39,728 hospitals are empanelled, 47% of them private.[^1] The national compliance machinery remains what it was a week ago: no published milestone, no penalty, no de-empanelment rule. What changed this week is that a state published its own substitute for enforcement, and it is a photograph.

Andhra Pradesh's health department ran a statewide trial of its Sanjeevani consolidation on December 10 across 1,800 PHCs and UPHCs, ahead of a formal launch in Kakinada on January 23.[^6] Sixty vertical-programme applications — e-Asha, TB Express, STEMI among them — are being merged in stages rather than at once, to avoid the server failure that a single cutover invites. No primary health centre is cleared on paper: field teams must upload geotagged photographs to a central monitoring app proving staff training, working power backup, linked ABHAs and completed mock outpatient runs. High-speed internet is live in 1,400 facilities (1,130 primary clinics, 270 hospitals), with full broadband promised by December 20; power backup ordered for 1,746 primary centres; ₹75,000 sanctioned per clinic for a consultation space and virtual-care pod; 4,955 doctors and "Sanjeevani Mitras" to be trained by month-end. The system sits on 39.2 TB at the State Data Centre, and IIT Madras is setting baseline benchmarks for follow-up rates and repeat testing.[^6] The merges carry their own calendar: reproductive and child health by December 20, non-communicable disease by December 31, ten central portals including U-WIN and Ni-kshay by January 31, and electronic health records at secondary and teaching hospitals from March.

This is the most concrete readiness regime any state has published, and its weakness is exactly its strength. A geotagged photograph proves the room, the router and the training roster; it does not prove that a discharge summary was written as a linked record. The layer now has two competing compliance models — a national instruction with no verification and a state verification with no clinical measure. A third data point makes the gap plain: 1,449 facilities have been nominated as "Model ABDM Facilities", 783 public and 666 private, across 39 model districts, against 39,728 empanelled hospitals (our comparison).[^1] Nine days out, the model is a sample, not a rollout.

### 3. A court orders an ABDM register, and the ministry writes the disclaimer

On December 9 the Ministry of Health issued a public notice that turned ABDM into a court-ordered ledger. Every clinic, hospital and centre that administered stem cell therapy to patients with autism spectrum disorder before January 30, 2026 must register on the Health Facility Registry, declare the fact through a new field in the HFR registration form, and ensure every such patient is registered through an ABHA in an ABDM-enabled HMIS; facilities without an HMIS must either integrate or adopt e-Sushrut Clinic.[^7][^8][^9] The mechanism implements a Supreme Court order of October 13, 2026 in *Yash Charitable Trust & Ors. v. Union of India*. The ministry added the sentence that matters: registration on the HFR, generation of an ABHA or maintenance of records "shall not be construed as approval, authorisation or recognition of stem cell therapy for ASD as a routine clinical service."[^7]

The purpose is defensible — families who paid for an unproven therapy need their records preserved and their cohort findable — and the instrument is revealing. In Indian health care the only durable place to put a patient cohort is an ABHA-linked record inside an HMIS. That is what the layer has become: not a convenience for the well-connected, but the state's default filing system, used by a court to make a remedy possible.

Two consequences follow. First, the fallback for facilities with no software is the same e-Sushrut Clinic that, across the country, averages five linked records per onboarded facility — so the register may exist as a list of clinics rather than a list of patients.[^1] Second, the obligation lands on facilities, many of which treated these children at clinics that may since have closed, with a January 30 deadline and no published count of either facilities declared or patients registered. If this register is to serve the litigation that created it, the ministry should publish the number of facilities that declared, the number of patients whose ABHA was created, and what happens to a patient whose clinic no longer exists.

### 4. The Farmer ID becomes a fertiliser ration

The week's most consequential number was 21%. Financial Express reported on December 11 that the Framework for Fertiliser Sales — the pilot that links a farmer's land record and sown crop to a fertiliser booking verified at the point-of-sale device — has cut urea sales 21% and DAP 13% year on year across 440 districts in 30 states since June 2026, with an official Kharif saving of ₹1,470 crore.[^3] The state spread is the story: Jharkhand −65%, Rajasthan −64%, Maharashtra −46%, Karnataka −42%. Madhya Pradesh, running its own e-Vikas stack across 55 districts, cut Kharif consumption from 3.6 to 3.2 million tonnes and booked ₹764 crore in savings.[^10]

Both readings of that number are available and the government has published nothing that distinguishes them. As leakage control it is a success: subsidised urea at ₹6/kg has been the most divertible commodity in the Indian countryside, and the same reporting credits the framework with a 37% fall in sales in select border districts between Kharif 2025 and 2026.[^10] As exclusion it is a warning: the largest falls are in Jharkhand and Rajasthan, two states where the land record is weakest and tenancy is commonest, and where a farmer without a clean Record of Rights has no entitlement to book against. National fertiliser sales were already down 3.7% for April–October on monsoon and complex-fertiliser prices, so the 21% is a differential, not the base trend (our reading).

The registration side is not finished either. Haryana's enrolment progress report of December 11 records 14,29,563 farmers registered against 20,98,938 targeted — 32% still outside with the state's own December 31 deadline, and Nuh at 50.5% — while registration is now a condition for listing on the portal used to sell produce.[^11] Assam's answer, announced on December 16, is a statewide mutation drive from December 25 under Mission Basundhara 4.0, aimed at land still recorded in a dead father's or grandfather's name, expected to add 2–3 lakh farmers and take the state to nearly 27 lakh.[^12] Odisha's rollout has been stalled by the same defect.[^13]

The missing number is the one the system already logs: how many farmers were refused a booking at a POS because their Farmer ID, land record or sown-crop entry did not match, by district and week. A 21% decline is either ₹1,470 crore of diverted urea or a season of refusals, and only the refusal count can tell them apart. Until it is published, the fair rule at the counter is a provisional entitlement for any farmer with a clean Aadhaar, a land record and a sown crop, and a date for the correction.

### 5. Two crore challans and twenty lakh cases: what the Lok Adalat cleared

The fourth National Lok Adalat of 2026, held on December 12, settled 2,24,37,247 matters across 26 states and 7 Union Territories, involving ₹6,171 crore, on tentative figures released by NALSA.[^4][^5] The split is what matters: 2,04,48,993 were pre-litigation matters and 19,88,254 were cases already pending before courts.[^4] Manipur's sitting moved to December 19, Rajasthan's to December 19–20 and Delhi's to January 9, 2027, so the totals exclude three jurisdictions.[^4] Awards carry the finality of a decree, are not appealable, and refund the court fee.[^5]

This is the eCourts layer working as designed, and it is worth naming precisely why. Long-pending cases were identified through the National Judicial Data Grid — the pendency database that is the least glamorous and most consequential piece of judicial DPI — and routed to benches that could dispose of them by consent.[^4] Nineteen lakh eighty-eight thousand live cases cleared in a single Saturday is real relief for the litigants in them. But the headline number is 89% pre-litigation business, largely traffic challans and bank recovery, and the day's dent in pendency is roughly 3.7% of the 5.4 crore cases pending in district and taluka courts (our arithmetic).[^4][^14] A single-day figure that mixes a cleared challan with a contested accident claim cannot be read as pendency relief, and should not be reported as one.

The consumer test for the next sitting is unglamorous: disposal published by case type and by age of case, the share of awards that involved an actually contested matter, and how many litigants reached the bench through a virtual or mobile eSewa channel rather than in person. The adalat is a good institution being measured by a bad aggregate.

## Cross-layer connections

- **L1 — Identity:** the same Aadhaar that mints an ABHA mints a Farmer ID, and in both cases the credential is now a condition of a service — a PM-JAY admission, a bag of urea.[^1][^3]
- **L2 — Payments:** the health layer's payment rail is barely switched on (63,820 Scan & Pay transactions in 58 facilities) while the agriculture layer's subsidy rail, ₹2.17 lakh crore in FY26, is now gated by an identity check at the point of sale.[^1][^3]
- **L3 — Data exchange:** HIE-CM consent, an HFR declaration field and an e-Sushrut record are all the same unit — a record someone can later retrieve. The layer keeps building the container and publishing the count of containers.
- **L4 — Commerce:** the Haryana mandi rule and the PMFBY enrolment condition turn a registry entry into market access; the fertiliser POS turns it into an input.[^3][^11]
- **L6 — Governance:** a court used ABDM as its register, and NALSA used the NJDG as its worklist — two cases of the state treating its own DPI as the filing cabinet of last resort.[^4][^7]
- **L7 — Trust:** the Secure Data Environment for de-identified PM-JAY data and the AI sandbox are the year's real architecture story, and both depend on records that the layer has not yet shown it can produce at the point of care.[^1]

## Watchlist

- **December 20:** Andhra Pradesh's broadband deadline and its RCH merge; the first state test of whether a photograph predicts a record.
- **December 31:** the HMIS gate, the SASCI completion report, and whether any empanelled hospital loses scheme patients for non-compliance — or the deadline passes unenforced.
- **December 25:** Assam's mutation drive opens; the count of inherited-land titles corrected is the honest denominator for AgriStack.
- **January 9, 2027:** Delhi's Lok Adalat; the first sitting where the capital's pendency meets the NJDG worklist.
- **January 30:** the autism stem cell register closes; facilities declared and patients given an ABHA should be published, not summarised.
- **Any week:** the refusal count at fertiliser point-of-sale devices, by district. It is the only number that separates a saving from an exclusion.

[^1]: https://www.pib.gov.in/PressReleseDetailm.aspx?PRID=2349453&reg=1&lang=1
[^2]: https://smarthospitalindia.com/__l5e/assets-v1/bbd5b60f-0369-4a44-b6bf-4a89e855624d/nha-abdm-hmis-order-october-2026.pdf
[^3]: https://www.financialexpress.com/policy/economy/use-of-digital-farmer-ids-depresses-fertiliser-sales/4407674
[^4]: https://www.deccanherald.com/india/over-224-crore-cases-settled-at-national-lok-adalat-disputes-worth-rs-6171-crore-resolved-4252088
[^5]: https://www.livelaw.in/news-updates/4th-national-lok-adalat-settles-over-224-crore-cases-across-states-union-territories-562401
[^6]: https://www.newindianexpress.com/states/andhra-pradesh/2026/Dec/12/ap-integrates-60-health-portals-into-a-single-digital-platform
[^7]: https://www.thehindu.com/sci-tech/health/health-ministry-mandates-registration-of-facilities-that-administered-stem-cell-therapy-for-autism-before-january-30/article71795312.ece
[^8]: https://health.economictimes.indiatimes.com/news/policy/centre-asks-hospitals-to-register-patients-who-received-stem-cell-therapy-for-autism-before-january-30/136589492
[^9]: https://www.newindianexpress.com/india/2026/Dec/09/centre-mandates-registration-of-autism-patients-receiving-stem-cell-therapy
[^10]: https://www.financialexpress.com/policy/economy-115-mn-farmers-now-have-digital-ids-linked-to-land-records-4400875
[^11]: https://www.tribuneindia.com/news/haryana/agristack-scheme-hits-slow-lane-32-farmers-still-outside-ambit
[^12]: https://www.sentinelassam.com/north-east-india-news/assam-news/assam-to-launch-statewide-land-mutation-drive-on-december-25-under-mission-basundhara-40
[^13]: https://www.industryodisha.com/odisha-1/land-record-gaps-stall-odisha-s-agristack-farmer-registration
[^14]: https://www.newindianexpress.com/india/2026/Dec/07/what-remains-to-be-done-in-ecourts-phase-iii-meghwal-sets-targets
