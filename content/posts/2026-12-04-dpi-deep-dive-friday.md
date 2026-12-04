---
title: "DPI Deep Dive — Friday | December 04, 2026"
date: 2026-12-04T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Friday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Friday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Friday | December 04, 2026

**Focus Layer:** L5 — Sectoral Infrastructure: ABHA/ABDM, AgriStack, eCourts
**Coverage Period:** November 27 – December 4, 2026

## Executive summary

The week's most important sectoral decision wasn't a launch: the National Health Authority made **KYC verification mandatory for ABHA creation, registration and authentication**, and told states that only KYC-verified ABHA numbers will count for ABDM monitoring and reporting.[^1] It is being run as a campaign, with facilitation desks and Aarogya Setu 2.0 as the recommended route, against a base of 98.99 crore ABHA accounts whose verification status nobody has published.[^2][^3] In parallel, the NHA closed its first ABDM master-trainer cohort for nine States and UTs and put claims exchange (NHCX) on the curriculum, while NITI Aayog convened a pilot on ABHA-linked longitudinal records in Udham Singh Nagar, Uttarakhand.[^4][^5] On the farm side, AgriStack now sits under a data-protection clock: the DPDP Rules notified on 13 November 2025 treat every individual under 18 as a child and make verifiable parental consent a duty from 13 May 2027 — and the Agriculture Ministry's Farmer ID process, a second Aadhaar-linked registry built on the same land record, says nothing about it.[^6][^7] Neither does Maharashtra's 6 November exception resolution, which is the reported gateway for farmers outside the normal registration process and still has no published exception-processing rate, even though 1.44 crore Farmer IDs now exist against 1.71 crore account-holders.[^8] Meanwhile, the eCourts layer spent the week with no new Phase III announcement, which makes this the moment to say what the layer actually did: a 2 December Supreme Court groundbreaking that puts another **e-Sewa Kendra** on the ground floor of the new lawyers' chambers block, and Tamil Nadu's district-by-district recruitment of contract data-entry staff for its kendras.[^9][^10] The connecting thread is the same one the layer has been building towards all year: identity rails are moving from "who has a number" to "who can use it", and disclosure about those gates is still not part of the launch.

## Key developments

### 1. ABHA becomes KYC-first: 98.99 crore accounts meet the Aadhaar door

On 2 December, the Andaman and Nicobar Administration published the NHA instruction in the daily e-paper: **KYC verification is mandatory for ABHA creation and authentication**, and "only KYC-verified ABHA numbers will be considered for official ABDM monitoring and reporting, as per revised guidelines." The notice says the measure aims to "prevent duplicate or unauthenticated ABHA numbers and maintain accurate and reliable digital health records," and directs citizens to use Aarogya Setu 2.0 or an ABHA facilitation desk at a public facility; those who already have an ABHA are advised to check KYC status and complete verification.[^1]

The scale question is the story. NHA's own dashboard recorded **98.99 crore ABHA accounts** as of 19 November 2026, with 45.26 lakh created that month alone.[^3] How many are KYC-verified has not been published. The developer documentation for the national health interface is clear about how the non-KYC route works: a mobile-OTP ABHA address "is not KYC-verified and comes with no 14-digit ABHA number."[^2] Every account created that way now has to be upgraded at a facility — the notice does not say by when. If a large share of the 98.99 crore came in that way, the gate is not an edge-case cleanup; it is a queue at tens of thousands of registration counters.

Two things follow. First, the NHA owes a public number for KYC-verified ABHAs before and after the gate — not a facility count, not a new record count. Without it, the consumer cannot tell whether this is quality control or a queue. Second, the KYC route is Aadhaar: for a family that has an ABHA but no linked Aadhaar mobile, the path is a facilitator at a facility, and the Andaman notice shows what that looks like in practice — a desk where a citizen can do both creation and verification.[^1] That is better than abandoning them, but it puts the burden of the cleanup at OPD counters, which is where the time-motion evidence already says the queue lives.

The timing deserves a place in this story too: the standalone ABHA app is being wound down and the citizen entry point moved to Aarogya Setu 2.0, launched by the Health Minister on 29 June 2026.[^20] The "do it yourself" route to KYC is now a general-purpose application millions of people already have. That is a defensible call, but it does hand a health identity to a consumer app that also hosts other government services — a purpose-limitation trade-off that the NHA instruction does not address.

### 2. The claims and master-trainer push: ABDM's bridge to money and people

The week's other health signal was about conversion from records to rupees. The NHA closed its **first batch of ABDM Training of Master Trainers** on 1 December at the IIT Kanpur outreach centre, covering nine states and union territories, and the curriculum was not the consumer-facing one: integration, Agentic Sandbox, **NHCX**, SAHI, BODH, health analytics, AI and IEC.[^4] A day earlier, NITI Aayog's Member (Health) chaired a meeting on the Udham Singh Nagar pilot on ABHA-linked longitudinal records and the integrated digital ecosystem around them, building a model for the ABDM agenda in the coming year.[^5]

The NHCX mention is the important one. The National Health Claims Exchange is ABDM's insurance lane and its most consequential consumer product: a standardised claim moving between hospital, insurer and payer rather than a PDF uploaded to a TPA portal. The NHA's own 5–6 November National Review in Kolkata reviewed the operationalisation of NHCX and named ABDM-enabled hospital information systems as the requirement for integration across PM-JAY empanelled hospitals.[^11]

But training master trainers is the input. The output is the claim packet a patient's family is asked for at discharge. As this desk has written before, NHCX integrations will be judged on whether the hospital can confirm the policy, the pre-authorisation and the cashless status inside the promised clock — IRDAI's master circular asks for a cashless decision within one hour and discharge authorisation within three[^12] — and not on how many hospitals attended a training. Neither the NHA nor IRDAI publishes a turnaround series for claims that move through NHCX. That is the disclosure gap the consumer should press on: a published NHCX turnaround series, by insurer and by hospital type, would do more for trust than any new workshop.

### 3. AgriStack's new exclusion risk: the DPDP rule that treats Aadhaar under 18 as a child's data

Liability here is not the registry's alone. Section 9(1) puts the verifiable-parental-consent duty on **every data fiduciary** before processing a child's data; the only carve-out is for classes and purposes the Government lists under section 9(4), and Rule 12's list for that carve-out is built around healthcare, education, childcare and child safety — not land records or farm benefits.[^6][^7] So the Digital Agriculture Mission's state registries, and the software vendors they buy from, are fiduciaries for a minor's plot in the same way a hospital is for a minor's prescription. The Agriculture Ministry's own Farmer ID guide does not mention the rule; the process as published is Aadhaar, a mobile number linked to Aadhaar, and land record details, then a visit to the state registry or a CSC or village camp.[^13]

The paper trail matters here. The Digital Agriculture Mission had more than **110 million Farmer IDs by 23 October 2026**, reportedly ahead of its March 2027 target, and the Digital Crop Survey is expanding alongside it.[^14] The legal question the DPDP rules now pose is simple on its face and impossible to answer from a government guide: a minor landholder — a daughter recorded as an heir on a plot, an orphan-headed household, a child in a joint family — is a data principal under the Act. Is the Farmer Registry asking for parental consent? If not, from next May the Farmer ID is being issued on a basis the law no longer permits for that class, and the state benefits that depend on it are the ones at risk of being denied on a technicality.[^6]

The narrower, ticket-sized version is in the Act, not the rules. Under the legitimate-use route for welfare in section 7(b), the State may process personal data "in order to provide" a subsidy, benefit or service where the data principal has previously consented or where the State has published a notice that it will do so — and "in such manner as may be prescribed", which Rule 5 then ties to the Second Schedule standards for State processing.[^15][^16] None of that waives the child-consent duty. So the states should publish, now, the minor-landholder consent route for AgriStack and the analogue fallback a farmer can use where the ID cannot be fetched or verified — and the Board should publish the first notices it receives under each.

### 4. Maharashtra's exception GR: 1.44 crore IDs, 84.6 lakh PM-KISAN, 78,000 forest-rights holders

Maharashtra's 6 November government resolution, reported on 26 November, is the clearest test case of the year for the "farmer outside the normal process". The state says its 1.44 crore AgriStack Farmer IDs put it second in the country, against 1.71 crore account-holders in the 2021 agriculture census. Within that, **84.6 lakh of 85.58 lakh PM-KISAN beneficiaries** have an ID, and of roughly 2 lakh forest-rights title holders, **78,000** are registered. The Revenue Department issued guidelines under the GR for "exceptional cases," with verification by the village revenue officer, land survey by the mandal officer, and final acceptance by the tehsildar before the data goes to the central project management unit.[^8]

Those two numbers do the work. The PM-KISAN coverage is effectively universal, which suggests the ID is already the operating gate for the flagship transfer. The forest-rights count is 39% — a population that this desk has documented in Andhra Pradesh as among the hardest to register, because Individual Forest Rights titles are joint, under a single name, or pending.[^17] The GR's flow — village officer, mandal officer, tehsildar — is a 3-step exception process run on a paper trail. Whether it produces IDs in weeks or months is the only number that matters for the next drought or crop-loss payment.

There is one more layer: e-KYC. The drought-relief reporting for Maharashtra in November said ₹4,372.83 crore had reached 87,45,669 farmers and that the state had asked farmers to complete AgriStack Farmer ID registration and e-KYC to keep receiving payments.[^18] A Farmer ID without e-KYC is an enrolment; a payment needs a usable account. The state should publish the monthly count of farmers who were denied a payment for identity or e-KYC reasons, by scheme, alongside the exception-GR turnaround. That is a small table that would settle most of the AgriStack argument in 2027.

### 5. eCourts: no new launch, and that is the finding — a new e-Sewa Kendra and a staffing wave in Tamil Nadu

This desk's rule for the justice layer is to report dated Phase III releases rather than recycle digitisation totals. In this window there was **no new eCourts Phase III announcement** that this scan could verify. What did happen is more telling about how the layer actually grows: on 2 December the Supreme Court held the groundbreaking for a new lawyers' chambers and arbitration building, and the plans put an **e-Sewa Kendra on the ground floor for court users**, alongside barrier-free access and 898 lawyer chambers.[^9] The kendra is now a fixture of the court estate, not a pilot.

The staffing side is where the consumer stake sits. Tamil Nadu's district judiciary ran a recruitment under **Madras High Court Notification 217/2026** for e-Sewa Kendra data-entry operators, with district-by-district shortlists, viva-voce marks and waitlists published from late October through November in Kanchipuram, Erode, Villupuram, Thoothukudi, Tiruchirappalli and Theni; the posts are contract staff.[^10] The Madras High Court has also launched an automated e-mail push of cause lists for advocates and a mobile e-Sewa van "justice at doorstep" programme.[^19] The direction is right — the kendra is moving towards litigants rather than the other way round — but a national network of 4,400 kendras run by contract data-entry staff is a different institution from a permanent court service. When the first national eSewa audit is published, the contract terms, the training and the turnover should be in it.

The gap that no launch has closed is the one the Karnataka marks-card failure exposed in the documents layer: the digital front door is only as good as the record behind it. A litigant at an e-Sewa Kendra, a farmer at a camp, and a patient at a facilitation desk all face the same test this month — does the record exist and is it verifiable. The sectoral layer's next phase is a record-quality phase, and the KYC gate, the parental-consent gap and the exception-GR turnaround are the three indicators to track.

## Cross-layer connections

- **L1 — Identity:** the ABHA KYC gate and AgriStack's e-KYC both make an Aadhaar check the price of a usable sectoral identity — the same shift from issuance to verification.[^1][^6][^8]
- **L7 — Trust & Privacy:** the DPDP child-consent duty arriving in May 2027 is the main legal exposure for AgriStack's minor landholders, and the section 7(b) notice route for welfare is where the remedy has to be written.[^6][^15]
- **L2 — Payments:** NHCX and PM-JAY claims are the health layer's transfer rails; ABDM-enabled hospital systems are the precondition for the claim to move at all, and the turnaround series is the consumer test.[^11][^12]
- **L3 — Documents & Data Exchange:** the e-Sewa Kendra is the analogue-to-digital bridge for court records; its staffing model and the quality of the source record decide whether the bridge works.[^10]
- **L4 — Commerce:** a verified Farmer ID is the interface between the Registry and the procurement, fertiliser-booking and Kisan-credit systems — which is why the exception process, not the enrolment counter, is the number that matters.[^8][^18]

## Watchlist

- **KYC-verified ABHA count, before/after:** ask NHA for the number of KYC-verified ABHAs on 1 December and the monthly rate of completion. If the gate is working, the number should rise without the fee of a fresh enrolment.
- **DPDP notices for welfare processing:** the published section 7(b) notices and Second Schedule standards for AgriStack, PM-JAY and state welfare registries.
- **Maharashtra exception GR:** first published count of applications, approvals, rejections and average days to a Farmer ID for exceptional cases.
- **NHCX turnaround:** a first public series of insurer response times to cashless requests and discharge authorisations.
- **eSewa Kendra contract data:** the number of kendras staffed, against the Phase III target of 4,400, and their contractual terms.

[^1]: https://dt.andamannicobar.gov.in/epaper/03122026091105016.pdf
[^2]: https://developer.eka.care/docs/hie-cm/workflows/create-abha-mobile-otp
[^3]: https://www.vaidyaone.com/abdm-statistics
[^4]: https://www.facebook.com/AyushmanNHA/posts/two-days-of-learning-discussion-and-hands-on-practice-now-its-time-to-take-the-l/1507035291519803
[^5]: https://x.com/AyushmanNHA/status/2127738318280671232
[^6]: https://dpdp.ind.in/rules
[^7]: https://verticomply.com/blog/dpdp-rules-2025-health-apps-india
[^8]: https://www.dailyexcelsior.com/1-44-crore-farmer-ids-issued-in-maharashtra-under-agristack-second-highest-in-country
[^9]: https://www.sci.gov.in/groundbreaking-ceremony-for-lawyers-chambers-and-facilities-for-arbitration-and-mediation
[^10]: https://kanchipuram.dcourts.gov.in/category/news
[^11]: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2333617&reg=3&lang=1
[^12]: https://www.vcdoctor.com/blog/nhcx-integration
[^13]: https://agriwelfare.gov.in/schemes?aud=Agri-business
[^14]: https://www.downtoearth.org.in/agriculture/digitisation-rush-how-agristack-can-be-more-inclusive
[^15]: https://grc-flow.com/blog/dpdp-act-exemptions
[^16]: https://www.taxmann.com/post/blog/exemptions-under-dpdp-act
[^17]: https://www.theindiaforum.in/forum/what-happened-all-time
[^18]: https://www.bighaat.com/kisan-vedika/blogs/maharashtra-drought-relief-payment-status-farmer-id
[^19]: https://theni.dcourts.gov.in/documents
[^20]: https://www.algonsolutions.com/blogs/e-sushrut-clinic-vs-paid-clinic-software
