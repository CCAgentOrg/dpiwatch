---
title: "DPI Deep Dive — Wednesday | December 16, 2026"
date: 2026-12-16T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Wednesday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Wednesday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Wednesday | December 16, 2026

**Focus Layer:** L3 — Documents & Data Exchange: DigiLocker, EntityLocker, the Certifying Authorities behind eSign, API Setu, and the data-sharing registers underneath them
**Coverage Period:** December 9 – December 16, 2026

## Executive summary

Three deadlines fell inside seven days, and the layer answered all three with a date rather than an audit. The Controller of Certifying Authorities (CCA) ordered on 8 December that fresh end-user digital signature certificates carry a maximum validity of **one year, with immediate effect**, and moved Indian PKI from RSA-2048 and ECC P-256 to RSA-4096 and ECC P-384 for fresh certificates from 1 January 2027.[^1] The next day the Reserve Bank published its Q-SAFE committee report, which concedes that only about **16 per cent** of 80 surveyed financial institutions have completed a formal quantum impact assessment, that roughly **56 per cent** have not begun post-quantum migration, and that only about a third inventory their cryptographic assets.[^2][^3] Union ministries were separately due to publish data-sharing frameworks and dataset registers by **6 December**; when a World Bank economist checked the National Data Governance portal on 8 December, the ministry-wise status table "contained no entries."[^4] Kerala supplied both the best news and the most honest datapoint: all **1,034** local self-government institutions onboarded to DigiLocker with 20 document types on 10–11 December[^5] — two days after the Local Self-Government Minister told the Assembly that K-Smart, the front door to those same records, was hobbled by "technical hitches and outdated software."[^6] And EntityLocker went live on the National Single Window System for DPIIT startup recognition on 7 December.[^7]

The two halves of the layer now move at different speeds. Issuance compounds quietly — municipal trade licences, water receipts, a research council's membership certificate, 20 certificates per panchayat. The cryptographic substrate that decides whether any of it can be trusted in 2030 has been handed two deadlines by two regulators who do not, in public, appear to be reading each other.

## Key developments

### 1. CCA cuts DSC validity to one year and orders 4096-bit keys — while RBI concedes the sector is not ready

The CCA order of **8 December 2026** (F. No. E-3186222/1366/2026-27) is the most consequential change to India's signing infrastructure since the IT Act's Second Schedule was operationalised.[^1][^8] It does four things. Fresh end-user DSCs get a maximum validity of one year, effective the date of issue, which retires the two- and three-year certificates that CAs have sold for years. From **1 January 2027**, fresh DSCs must use RSA-4096 or ECC P-384 instead of RSA-2048 and P-256. Every licensed CA must submit revised Certificate Signing Requests carrying the new parameters **by 18 December** and a compliance report on key parameters, infrastructure upgrades and implementation status **by 30 December**. And all CA websites, subscriber portals, application interfaces and APIs must be protected end-to-end with **TLS 1.3**.[^1][^8] Existing certificates are not cancelled or retrospectively shortened; non-compliance "may attract appropriate regulatory action" under the IT Act.[^8]

The order is right on substance: a one-year cap shortens the tail of long-lived certificates a quantum adversary could harvest and later break, and the parameter bump buys margin against classical attacks that get cheaper with AI-assisted cryptanalysis. It is silent where trust is decided, though. No published list of which CAs have re-issued their hierarchies under the new parameters, no requirement to publish the key-ceremony attestation behind them, and no consumer-facing schedule of what forced annual renewal costs — chartered accountants, company secretaries, directors and anyone filing GST, MCA, income-tax or tender documents now renew every twelve months instead of every two or three years, at CA pricing nobody has discussed publicly.[^9]

The RBI's Q-SAFE report of **9 December** makes the gap explicit. Its SETU framework — four principles, eight pillars, 21 recommendations, feedback open until **22 December** — sets December 2027 for foundations, 2028 for migrating high-priority systems and 2029 for full post-quantum or hybrid adoption across BFSI, which the Department of Science and Technology classes as critical information infrastructure.[^2][^3] None of it binds yet. The survey is the worrying part: institutions that cannot list their own cryptographic assets cannot know which signing path breaks first, and these are the institutions generating eSigns, e-stamps and digitally signed loan documents at scale.

### 2. The 6 December register deadline passed with an empty table

The instruction came from the Cabinet Secretariat on **7 September 2026**, following a Committee of Secretaries decision of 15 May: every ministry was to form a Data Governance Committee within 15 days, prepare a data-sharing framework and dataset register within 60, and publish both within 90. MeitY's roadmap fixed publication at **6 December 2026**, with a Chief Data Officer in each ministry responsible for keeping the register live.[^4] On 8 December the ministry-wise status table on the National Data Governance portal showed no entries — possibly a reporting lag, but not a good sign at the deadline.

The draft Model Data Sharing Framework ministries are meant to copy allocates risk in one direction: classification defaults to the more restrictive category ("when in doubt, the higher category applies"), and "silence is not approval for Category 2 and above." A named dataset owner is accountable for "justified refusal or delay," but the framework does not say how that accountability is enforced. Where approving carries documented personal responsibility and refusing carries nothing specified, refusal becomes the default.[^4] At state level the portal lists 34 states and union territories: **22** have published a State Data Governance Committee notification and **nine** a state data-sharing policy.

The precedent is not encouraging. MoHUA appointed City Data Officers in 100 Smart Cities in 2019; by the second assessment cycle **58 of 100** scored below the certification threshold, and scoring rewarded the appointment letter rather than anything the officer produced. The mission closed on 31 March 2025 with no public assessment of whether the posts survived.[^4]

MeitY separately published a **DEPA Framework for AI Training** (2 December): training data providers, consumers and "Data Collabs," secure data environments with federated learning, differential privacy, pseudonymised keys held by the originating agency, model validation, and royalty or access-fee models.[^10] Sophisticated design, and for now architecture without an operator. The registers are the prerequisite: you cannot route a training request to a dataset you have not catalogued.

**Why this is a consumer story.** The citizen is the integration layer between departments — a caste certificate fetched from one department to satisfy another, a land record carried as a printout between two wings of the same state. Every published register removes a walk the citizen should never have made. Every unpublished one keeps it, and DEPA adds a new question: who consented to this dataset training a model, and what does the citizen get for it.

### 3. Kerala puts 1,034 local bodies on DigiLocker — two days after admitting the front door is glitching

On **10–11 December**, DigiLocker announced that **1,034** local self-government institutions in Kerala — 6 municipal corporations, 87 municipalities and 941 grama panchayats — are onboarded as issuers and verifiers, putting roughly **3.5 crore** citizens within reach of digitally issued local records, with **20 documents and certificates** identified for digital issuance and verification and an integration with the K-SMART platform.[^5] This is the unglamorous work that makes a documents layer real. Birth, death, marriage, residence, income and trade-licence records are issued at the panchayat and municipality, not at the state secretariat; a digital locker that stops at the state capital is a showcase, not infrastructure.

The counter-datapoint arrived on **8 December**. Replying to a calling-attention motion by MLA Varghese Mamman, Local Self-Government Minister K.M. Shaji told the Assembly that technical hitches and outdated software had caused glitches in K-Smart, delaying birth, death and marriage certificates, and overburdening LSGI staff who use the same platform for property and building tax, permits, trade licences and grievances.[^6] K-Smart is the intended single front door — Kerala's stated plan, announced in August 2025, was a household ID through K-SMART for every household and full paperless governance by **31 December 2026**.[^11]

Both facts belong in one paragraph. Onboarding an issuer is a back-end achievement; a citizen meets the layer through a form that either works or does not, and a certificate that either carries the right date or a stale one. Kerala's certificate-less governance programme at KSITM had already integrated **104 of 109** targeted certificates in its first phase.[^12] The next milestone is not another integration count but a published list of the 20 LSGI documents, a stated maximum time from issue to the locker, and a correction route that does not make the citizen prove to one department what another department's register already says.

### 4. EntityLocker becomes the business side of the layer

EntityLocker, NeGD's counterpart wallet for organisations, moved from pilot to plumbing this week. On **7 December** it went live on the **National Single Window System**, so a startup applying for DPIIT recognition can have its verified documents fetched instead of re-uploaded.[^7] MeitY promoted its "Enterprise Vault" on 3 December for board resolutions, audit reports and meeting minutes; NeGD ran startup-facing campaigns on **10 and 11 December**; and Digital India invited private-sector organisations to onboard their company records, statutory registrations, licences, tax documents and business credentials on 12–13 December.[^13] The insurance regulator had already done its part: at an IRDAI workshop for chief compliance officers on 2 November, NeGD presented DigiLocker and Entity Locker use cases across the insurance value chain.[^14]

The consumer stake is indirect but real. Vendor onboarding, loan files, tender bids and insurer empanelment run on photocopies with a rubber stamp — GST registration, Udyam certificate, incorporation deed, board resolution. A forged GST certificate in a vendor file defrauds whoever relies on it, often including workers whose PF was never deposited. Fetching from the registrar instead of accepting a scan removes that class of fraud where it enters.

The gap is documentation. NeGD's public material names document categories but not, in what was reviewed for this piece, the registrars that issue into the locker or the requesters entitled to fetch from it, nor a public count of onboarded organisations. A business locker sold on "ease of doing business" needs a public issuer list more than a launch campaign, because a bank's compliance team will ask exactly that before accepting a fetched document over a stamped one.

### 5. The issuer tail widens — municipalities, professional bodies, and the verification economy

Two quieter additions show where the layer is heading. On **8 December** DigiLocker began promoting municipal and urban-service documents — trade licences, water receipts and certificates, property certificates and NOCs, payment and lease-rent receipts, scrutiny certificates, drawing PDFs, sanction letters — as digitally available.[^15] On **10 December** the Indian Council for Technical Research and Development's membership certificate became accessible there, a professional-body credential that previously existed only as a PDF attachment.[^16] Neither is a headline. Together they show a catalogue expanding sideways, from identity and education into the routine paperwork of urban life and professional standing.

The demand side is moving too. Background-verification vendors began telling HR teams in late November that UAN/EPFO and Form 26AS checks had stopped and identity verification had moved to DigiLocker consent flows[^17]; Attendo, a Petpooja product, launched SME background verification on 3 December in which the candidate completes seven checks on their own phone through a DigiLocker consent link.[^18] The reason is visible in enforcement: on 30 November the Income Tax department was reported to be probing data brokers over misuse of tax and PF data in employee-screening products.[^19]

That shift is an improvement and also an undocumented transfer of power. When a verifier fetches from DigiLocker, the consent screen is the only control, and the request scope — which documents, which fields, retained how long — is set by the requester's onboarding, not by the candidate. DigiLocker says access is logged; it publishes no per-requester request volumes, no count of verifiers whose access was revoked for over-fetching. For a layer whose claim is consent, that is the missing public register.

## Across the other layers

**L1, identity:** UIDAI's Circular 12 of 2026, dated 9 December, requires Authentication Service Agencies to implement ML-KEM key establishment over TLS 1.3 by 15 January 2027, with architecture filings due 16 December — the third cryptographic deadline in eight days, alongside the CCA order and RBI's Q-SAFE report. **L7, privacy:** the Data Protection Board's portal opened Consent Manager registration on 13 November, so the consent plumbing the documents layer depends on is being built in parallel by a different regulator.[^20] **L5, education:** Karnataka's board-issued marksheets and AP's APAAR-gated course platform, covered here last week, are the same pattern — the record moves from the issuer's register to a verifier's screen, and the identifier becomes the single point of failure.

## What to watch, and what to ask for

1. **Publish the 30 December compliance list.** Which CAs have re-issued under RSA-4096/P-384, which hierarchies remain on old parameters, and when each switches. That turns an internal filing into an assurance a bank can rely on, and lets the eSign market price renewal honestly before the first one-year cycle bites.
2. **Give the dataset register a date that is enforced.** The 6 December deadline produced an empty table. A second deadline needs a named officer per ministry, a published register that can be checked from outside, and — the part the model framework gets backwards — a default of approval with written reasons for refusal, so that the citizen stops being the API between two departments.
3. **Make the DigiLocker access log legible to its owner.** Every consent-based fetch already writes a log entry. Showing the citizen which verifier fetched what, when and for what stated purpose is a screen, not a redesign — and the only way the background-verification boom stays consent rather than becoming a new extraction channel.
4. **Treat local-body onboarding as infrastructure.** Kerala's 1,034 institutions and 20 documents are the national template. The measure is not issuers onboarded but the share of certificates that reach the locker within a stated time, correct on first fetch, with a correction route at the source.

The layer proved this week that it can onboard a thousand panchayats and harden a national PKI in seven days. It has not yet shown that it can publish the one thing that makes either trustworthy: the list of who was checked, and what they were checked against.

## Sources

[^1]: ETGovernment, Anoop Verma, "India strengthens digital signature security, prepares for transition to post-quantum cryptography," 9 December 2026 — https://government.economictimes.indiatimes.com/news/digital-india/india-strengthens-digital-signature-security-prepares-for-transition-to-post-quantum-cryptography/136586556
[^2]: Refogo News Desk, "RBI Q-SAFE Panel Sets 2029 Quantum-Safe Roadmap; Comments by 22 Dec," 10 December 2026 — https://www.refogo.com/news/rbi-q-safe-quantum-report-setu-2029-roadmap-december-2026
[^3]: Medianama, "RBI Q-SAFE panel urges crypto asset inventories," December 2026 — https://www.medianama.com/2026/12/223-rbi-21-point-setu-framework-quantum-safe
[^4]: Abhas Jha, "India Has Appointed Data Officers Before," India Decoded, 11 December 2026 — https://www.linkedin.com/pulse/india-has-appointed-data-officers-before-abhas-jha-zslxf
[^5]: DigiLocker (official account), "Digital Kerala, Empowered by DigiLocker!", 10–11 December 2026 — https://www.instagram.com/p/DgzMomqhy_C
[^6]: The Hindu, "Govt making K-Smart more user-friendly: K.M. Shaji," 8 December 2026 — https://www.thehindu.com/news/national/kerala/govt-making-k-smart-more-user-friendly-km-shaji/article71791526.ece
[^7]: DigiLocker (official account), "EntityLocker is now LIVE on NSWS," 7 December 2026 — https://www.instagram.com/p/DgpD_fCEYTJ
[^8]: TaxGuru, "CCA Restricts Fresh Digital Signature Certificate (DSC) Validity to One-Year Validity," reproducing Office Order F. No. E-3186222/1366/2026-27 dated 8 December 2026 — https://taxguru.in/chartered-accountant/cca-restricts-fresh-digital-signature-certificate-dsc-validity-year-validity.html
[^9]: A2Z Taxcorp, "Centre Strengthens Digital Signature Certificate (DSC) Security Framework; Restricts Validity of Fresh DSCs to One Year," December 2026 — https://a2ztaxcorp.net/centre-strengthens-digital-signature-certificate-dsc-security-framework-restricts-validity-of-fresh-dscs-to-one-year
[^10]: Legal 500 Intelligence (Khaitan & Co.), "MeitY Introduces Data Empowerment And Protection Architecture (DEPA) For AI Training," 2 December 2026 — https://www.legal500.com/intelligence/india/technology/meity-introduces-data-empowerment-and-protection-architecture-depa-for-ai-training
[^11]: Mathrubhumi, "Kerala goes paperless: AI-powered digital governance for all by 2026," 26 August 2025 — https://english.mathrubhumi.com/news/kerala/kerala-goes-paperless-ai-powered-digital-governance-for-all-by-2026-v03camds
[^12]: Express Computer, "From DigiLocker to AI, Kerala is Building the Future of Governance: Sandip Kumar, Director, KSITM," 2026 — https://www.expresscomputer.in/news/from-digilocker-to-ai-kerala-is-building-the-future-of-governance-sandip-kumar-director-ksitm/130475
[^13]: Digital India (official account), EntityLocker private-sector onboarding post, 12–13 December 2026 — https://www.instagram.com/p/Dg4PTfyCvgt
[^14]: BimaBazaar, "IRDAI Corner: Key Regulatory Updates for December 2026," workshop of 2 November 2026 — https://bimabazaar.com/2026-insurance-times/irdai-corner-for-december-2026
[^15]: DigiLocker (official account), "From Files & Folders to Digital Documents!", 8 December 2026 — https://www.facebook.com/OfficialDigiLocker
[^16]: DigiLocker (official account), ICTRD membership certificate post, 10 December 2026 — https://www.instagram.com/p/DgzLLejhxO9
[^17]: The Shape of Work, background-verification update note citing the 30 November change, with webinar of 10 December 2026 — https://www.linkedin.com/posts/the-shape-of-work_backgroundverification-hrcompliance-digilocker-activity-7535689658983256065-fYUU
[^18]: The Des Moines Register / EINPresswire, "Attendo Now Lets Businesses Verify New Hires Before Their First Day," 3 December 2026 — https://www.desmoinesregister.com/press-release/story/160533/attendo-now-lets-businesses-verify-new-hires-before-their-first-day
[^19]: The Times of India (Hyderabad), "I-T probe on data brokers for misuse of tax & PF info," 30 November 2026 — https://timesofindia.indiatimes.com/city/hyderabad/i-t-probe-on-data-brokers-for-misuse-of-tax-pf-info/articleshow/136275041.cms
[^20]: Legal 500 Intelligence (King, Stubb & Kasiva), "Technology Law Updates November 2026," on the Data Protection Board portal and Consent Manager registration from 13 November 2026 — https://www.legal500.com/intelligence/india/technology/technology-law-updates-november-2026

---

*DPI Watch tracks India's digital public infrastructure from a citizen-rights perspective. Figures are as published by the named sources and not independently re-verified beyond what is cited. See the [Daily DPI Brief](/posts/2026-12-16-dpi-brief/) for the wider week.*
