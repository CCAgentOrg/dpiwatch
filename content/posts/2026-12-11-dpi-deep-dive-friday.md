---
title: "DPI Deep Dive — Friday | December 11, 2026"
date: 2026-12-11T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Friday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Friday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Friday | December 11, 2026

**Focus Layer:** L5 — Sectoral Infrastructure: ABHA/ABDM, AgriStack, eCourts
**Coverage Period:** December 4–11, 2026

## Executive summary

This was the week the sectoral layer stopped asking whether people have an ID and started asking whether the ID can be produced on deadline. On December 10 Uttar Pradesh launched an ABHA drive under which ASHA workers enumerate every household door to door for a month, declaring "One Citizen, One Health Identity".[^1][^2] That is an unusual instrument for a health account whose consent is meant to be individual, and it is a response to a gate the state health system has built around it: an NHA office memorandum of October 12 requires every PM-JAY empanelled hospital to run an ABDM-enabled hospital information system by December 31 or stop serving scheme patients.[^3][^4] Three days before that cutoff, the government published its AgriStack factsheet: 11.64 crore Farmer IDs as of November 30, five months early.[^5] The same week, states reported against a December 15 SASCI deadline that pays them for using the Farmer ID, not just issuing it,[^6] Odisha reopened Rabi crop-insurance enrolment with the Farmer ID made mandatory,[^7] and Haryana briefings put the same rule in front of mandi sales.[^8] The layer's successes are now almost all enrolment numbers; the layer's risks are all exclusion numbers that nobody publishes.

## Key developments

### 1. UP's month-long household enumeration: a push campaign for a voluntary account

On December 10, Varanasi district began an ABHA campaign titled "One Citizen, One Health Identity" that runs to January 10.[^1] The state's ABDM Mission announced the same drive as a statewide "ABHA Abhiyan": ASHA workers "will conduct door-to-door enumeration through e-Kavach to facilitate the creation of new ABHA IDs and linking of existing ones."[^2] ASHAs, community health officers and ANMs update every family member's details in the e-Kavach primary-care app and create the ABHA there; progress is reviewed daily from block to district and posted to the state's ABHA Drive portal, which tracks ABHA creation, e-Kavach ID creation and "ABHA seeding" facility by facility.[^1][^9]

The ABHA is the key an NHCX insurance claim hangs on, which is why the health system reads the count as an indicator.[^1] But an account whose consent was given to an ASHA at a doorway is not the same institution as one a patient created in the ABHA app. The National Health Authority's own dashboard code reserves separate columns for KYC and non-KYC ABHA counts and for KYC-verified and non-verified Scan & Register tokens, so the number exists.[^10] What has never been printed is the national total of KYC-verified ABHAs. Until it is, a month of enumeration tells the resident only that a card was made, not that the record underneath it will be usable at the next hospital.

The demands are small. Publish, by district and month, the number of e-Kavach households enumerated, the ABHAs created from them and the share that are KYC-verified. Publish the annual child-ABHA count separately: the DPDP Rules treat everyone under 18 as a child, and a door-to-door drive that enrols every family member will touch minors without an obvious consent route. And tell the ASHA, in writing, that she is not being scored on zeros she can no more produce than the household can.

### 2. The December 31 hospital gate: someone has to be on the other side of the OPD counter

The NHA office memorandum S-12018/505/2026-NHA, dated October 12, is blunt: to continue providing services under AB PM-JAY, "all Empanelled Healthcare Providers (EHCPs) under AB PM-JAY, shall have to mandatorily implement an Ayushman Bharat digital mission (ABDM) enabled Hospital Management information System (HMIS) within the prescribed timeline of 31st December 2026."[^3] State health agencies were asked to notify every public and private empanelled provider. Because PM-JAY empanelment is open to private hospitals, the instruction reaches well beyond government facilities: 39,728 hospitals are empanelled across 36 States and UTs as of this month.[^11] New empanellés have had to use an ABDM-enabled HMIS since March 1.[^12]

The order's gap is enforcement. It lists no milestone (M1 or above), no fine, no automatic de-empanelment, and no CMHIS transition route for the states that still run their own scheme systems. On December 31 the gate either closes on scheme services for a hospital without compliant software, or it does not — and nobody has said which. Nor are the staff trained for it: an Oxford Open Digital Health study of ASHAs using e-Kavach found digital-competency scores weakest on the data-and-information level, exactly the level a claims-linked record system asks for.[^13]

That is the consumer risk. A family reaching a PM-JAY counter in January with a valid card should not be turned away because the hospital's software cannot create their ABHA, and a hospital that satisfies the order with ABHA creation at the front desk while writing nothing to the record underneath passes an audit without changing a clinical outcome. Enforcement needs a quality bar: the share of discharge summaries written as linked, KYC-verified records, by hospital and State Health Agency.

### 3. AgriStack's milestone week: 11.64 crore IDs, and a December 15 payment clock

The PIB backgrounder of December 5 put the Farmer Registry at 11.64 crore IDs as of November 30, five months ahead of the March 31, 2027 target, against 10.31 crore on August 3, with the Rabi 2026–27 Digital Crop Survey at 676 districts, 4.91 lakh villages and more than 36.93 crore plots.[^5] The numbers matter because the registry is now the operating identifier for fertiliser distribution, MSP procurement and PMFBY rather than a parallel data store.

The money explains the speed. SASCI 2026–27 sets aside ₹13,000 crore for AgriStack, of which ₹10,000 crore pays for four use cases: ₹5,000 crore for AgriStack-enabled fertiliser distribution, ₹4,000 crore for MSP procurement, ₹500 crore for production estimation and ₹500 crore for Farmer ID-based enrolment and claim settlement with Digital Crop Survey validation under PMFBY.[^5][^6] The guidelines, though, pay for the output: assistance releases on milestone completion — a pilot in at least two districts, then beyond it — and every State must file a completion report to the Department of Agriculture and Farmers Welfare by December 15, with release recommended by December 31.[^6] States are now paid for whether the ID works in a scheme, not for how many they made, so the first round of approvals will be the best public evidence of who converted a registry into a delivery channel.

The counterweight: the factsheet repeats that farmers "retain control over the sharing of their information," but the registry's legal basis is not consent — under DPDP section 7(b) the State may process data to provide a subsidy on a published notice.[^5][^14] Consent-based sharing describes interoperability; it is not the DPDP notice a farmer can read before the first agent asks for Aadhaar. And 11.64 crore still has no denominator: the State-wise table puts Punjab at 3.72 lakh IDs, Bihar at 55.45 lakh and leaves West Bengal off entirely, against 2021–22 holdings that have never been published.[^15] A state-level share of ID-holders to holdings would turn the milestone into coverage; the government has the data.

### 4. Odisha and Haryana: the Farmer ID becomes a condition of insurance and of the mandi

The week showed the second gate in operation. Odisha's Cooperation Department opened Rabi 2026–27 PMFBY enrolment with Aadhaar and the AgriStack Farmer ID mandatory, a December 15 cut-off, free cover up to five acres and a nominal Re 1 per plot for bank verification.[^7] Haryana briefings, following the Chief Secretary's video conference of November 19, told districts that produce may not be sold in mandis this Rabi without a Farmer ID, with a procurement SOP still to be published.[^8] Neither is a surprise: the Centre made the Farmer ID a condition of PMFBY and RWBCIS enrolment from Kharif 2025 in eleven states, and in August 2026 refused the Kharif 2026 exemptions that Andhra Pradesh, Himachal Pradesh, Odisha and Uttarakhand had requested.[^16][^17]

The record behind the condition is inconsistent with its reach. Odisha said in August that around six lakh farmers had registered, against 22.49 lakh farmers paid ₹30,362 crore across Kharif and Rabi procurement, and its assembly replies say the ID is not a condition of selling paddy even while it is one for insuring the crop.[^18][^19] Haryana's briefing says produce "may not be sold" without one, which leaves the practical risk to whoever stands at the mandi gate. The countable figure is how many Rabi 2026–27 PMFBY applications were rejected for a missing Farmer ID, by state. Insurance is a contingent right; the proper default for a farmer with a clean Aadhaar, a valid land record and a premium in hand is a provisional policy and a date for the ID.

### 5. eCourts at December 7: the gaps named in public, one at a time

The justice layer's week was a review rather than a launch. On December 7 Law Minister Arjun Ram Meghwal reviewed eCourts Phase III (2023–2027, ₹7,210 crore) and named what remains: eSewa Kendras in every court complex, video conferencing extended to courts, jails and hospitals, online courts beyond traffic challans, a cloud repository for records, Digital Courts 2.1, and AI-assisted translation, transcription and pendency forecasting.[^20] The reported base is large — 18,735 district and subordinate courts computerised, more than 637.85 crore pages digitised to December 31, 2025, video conferencing in 3,240 court complexes and 1,272 prisons, 11 High Courts streaming live, 29 virtual courts handling 9.81 crore challans — but the live eCourts counters read 54.46 million pending cases in district and taluka courts alone.[^20][^21]

It matters that the gaps were named; a minister listing missing kendras and the absence of a record repository is more useful than another digitisation total. The consumer test is whether a litigant can file, pay, track and, where needed, attend a hearing from the district's kendra this quarter without being told to come back. The week's AI layer carries the same warning: an AI translation service and an OCR-based pendency forecast need a published evaluation method, not a slogan.[^20] The separate proposal to pilot evening courts in Delhi, Bihar and Andhra Pradesh is capacity arithmetic, not a substitute for the kendra.[^22] Without a public dashboard of kendra staffing, contract turnover and disposal times, the billions of pages describe the record rather than the litigant.

## Cross-layer connections

This week's three identity rules — ABHA via Aadhaar KYC, the Farmer ID via e-KYC, the hospital record via ABHA — are all reuse of a legacy credential for a new purpose.[^2][^5] At the **payments** layer, the PM-JAY counter meets the insurance claim through NHCX and the crop-insurance gate feeds a claims pipeline paid into Aadhaar-linked bank accounts, so a blocked Farmer ID surfaces months later as an unpaid claim. At the **data-exchange** layer, an HMIS that creates an ABHA but writes no linked record leaves a pointer to nothing, the same failure as a land record imported without a correction route. In **commerce**, AgriStack-Bharat-VISTAAR and mandi procurement pull the Farmer ID into market access: the Haryana mandi rule is the week's clearest case of an identity condition reaching the farm gate.[^5][^8] For **governance**, the ABHA Drive portal tracks creation but carries no public correction or deletion count, and the hospital desk cannot be the only place to fix a wrongly captured record.[^2][^9] The **trust** question ties them together: more schemes now condition a benefit on an ID, while the ABDM dashboard keeps KYC-verified counts behind an API key and AgriStack holds personal data under DPDP legitimate use rather than consent.[^5][^10][^14]

## Watchlist

- **National KYC-verified ABHA figure:** the first published number, by state, against the total accounts, and the same split for the minors enrolled in UP's December enumeration.
- **December 31 hospital test:** whether any PM-JAY empanelled hospital loses scheme services for non-compliance, and the State Health Agency's evidence standard.
- **SASCI AgriStack approvals:** the list of states recommended for release after December 15, and the use cases they were paid for.
- **PMFBY ID exclusions:** the number of Rabi 2026–27 applications rejected for a missing Farmer ID, by state, and whether Odisha or Haryana issues provisional cover.
- **AgriStack correction lane:** the count of land or crop record corrections, and the time taken from request to change.
- **eSewa Kendra coverage:** the number of court complexes with a functioning kendra and the disposal time per case that reaches one.
- **Haryana mandi SOP:** the published procurement rule, and whether the Farmer ID becomes a requirement or a preference at the gate.

[^1]: http://dev.uniindia.com/news/north/health-up-one-citizen-one-identity-campaign/4065435.html
[^2]: https://www.facebook.com/ABDMUPOfficial/posts/-abha-awareness-campaign-uttar-pradeshabha-abhiyan-starts-from-10-december-2026-/122132304093315759
[^3]: https://smarthospitalindia.com/__l5e/assets-v1/bbd5b60f-0369-4a44-b6bf-4a89e855624d/nha-abdm-hmis-order-october-2026.pdf
[^4]: https://smarthospitalindia.com/blog/abdm-enabled-hmis-mandatory-west-bengal
[^5]: https://www.pib.gov.in/PressNoteDetails.aspx?id=160995&NoteId=160995&ModuleId=3&reg=4&lang=1
[^6]: https://www.cag.gov.in/uploads/media/SASCI-Guidelines-2026-27-Dt-27-03-2026-069f455d6cf3f16-80343581.pdf
[^7]: https://ommcomnews.com/odisha-news/odisha-sets-dec-15-deadline-for-rabi-2026-pmfby-enrolment
[^8]: https://www.bighaat.com/te/kisan-vedika/blogs/meri-fasal-mera-byora-registration-haryana
[^9]: https://www.abdmup.in/ABHA
[^10]: https://dashboard.abdm.gov.in/abdm/
[^11]: https://current.websankul.com/ab-pmjay-50-crore-ayushman-cards-milestone-2026
[^12]: https://structurediq.co.in/blog/pm-jay-hospital-empanelment
[^13]: https://academic.oup.com/oodh/article/doi/10.1093/oodh/oqag009/8673209
[^14]: https://www.pib.gov.in/FactsheetDetails.aspx?Id=150834&reg=3&lang=2
[^15]: https://www.civique.io/pib/briefs/agristack-farmer-ids-11-64-crore-november-2026-digital-crop-survey-sasci
[^16]: https://sansad.in/getFile/loksabhaquestions/annex/185/AU1464_xPNcAS.pdf?source=pqals
[^17]: https://egov.eletsonline.com/2026/08/agristack-farmer-id-to-remain-mandatory-for-land-owning-farmers-under-crop-insurance-schemes
[^18]: https://www.newkerala.com/news/a/odisha-govt-clarifies-agristack-registration-not-mandatory-kharif-879.htm
[^19]: https://timesofindia.indiatimes.com/city/bhubaneswar/agristack-id-not-mandatory-to-sell-paddy-minister/articleshow/136167236.cms
[^20]: https://www.newindianexpress.com/india/2026/Dec/07/what-remains-to-be-done-in-ecourts-phase-iii-meghwal-sets-targets
[^21]: https://ecourts.gov.in
[^22]: https://www.thehindu.com/opinion/op-ed/can-evening-courts-solve-pendency/article71793029.ece
