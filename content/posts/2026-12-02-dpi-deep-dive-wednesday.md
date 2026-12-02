---
title: "DPI Deep Dive — Wednesday | December 02, 2026"
date: 2026-12-02T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Wednesday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Wednesday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Wednesday | December 02, 2026

**Focus Layer:** L3 — Documents & Data Exchange: DigiLocker, API Setu, eSign, National Academic Depository
**Coverage Period:** November 25 – December 2, 2026

## Executive summary

The documents-and-data layer spent the week proving something that is easy to forget when DigiLocker is described in crore-scale headline numbers: the wallet is only as good as the issuers behind it, and verification is only as good as the process that asks for it. Karnataka's recruitment authority could not fetch marks cards for most of 1.9 lakh applicants from DigiLocker or the state's university records system and fell back to manual entry; SEBI cleared the final KYC rules that reach NRI, OCI and foreign-resident investors on foreign soil; and the regulator's other KYC circular locks in 24 December for consolidating investor data at KYC Registration Agencies. Behind all of them sits eSign: every digital signature in this country begins with an Aadhaar OTP, and every new "paperless" claim inherits Aadhaar's failure modes. The picture over the seven days from 25 November to 2 December is of a layer with enormous reach (70 crore-plus registered DigiLocker users, over 900 crore issued documents) and uneven readiness at the endpoints that matter: the university that never uploaded a 2021 marks card, the applicant abroad whose mobile number cannot receive an Indian OTP, the KRA that must hold a record it cannot fully validate.

## Key developments

### 1. Karnataka's marks-card failure shows the wallet's weakest link is the issuer, not the app

On 1 December, Deccan Herald reported that the Karnataka Examinations Authority (KEA) had fetched only **45,827 marks cards from DigiLocker for roughly 1.9 lakh applicants** to 5,431 First Division Assistant, Second Division Assistant and equivalent Group-C posts.[^1] The authority has started pulling from the Unified University College Management System (UUCMS) instead and found, per an official, that "even there, marks cards are not available." It is now doing manual entry of marks. One official put the cost plainly: "Despite having a digital system in place, we were forced to do manual entry of marks. This is an added burden when we have series of exams to be held."[^1]

The failure has a boring, structural cause. UUCMS officials say marks cards for candidates who studied before the 2023-24 academic year are not on the system, because some universities would not adopt it from its 2021-22 start.[^1] The National Academic Depository (NAD), which feeds DigiLocker, has existed since 2020 and should hold them, but, as the same official notes, NAD carries a separate record for every year or semester and not a consolidated marks card the KEA can fetch in one call.[^1] KEA says it has also been asking boards and universities to standardise the format; this year CBSE and ICSE students were the hardest to fetch.[^1]

There is a money question here that a candidate cannot answer. KEA says it paid ₹9 crore to the higher education department to maintain UUCMS and has sought another ₹30 crore through the finance department.[^1] Whatever the accounting, the service gap is real and it lands on people who have no way to fix it: candidates whose universities never uploaded the record to NAD cannot fetch it, cannot correct it in DigiLocker, and cannot produce it from a clean source. They end up submitting paper in a process that told them it was paperless.

The lesson is that a document wallet is an interoperability claim, and interoperability is measured at the edge. DigiLocker's requester API is well documented, and issuers publish through API Setu's onboarding process, but no amount of platform maturity fixes an institution that has not onboarded, has lapsed, or publishes one record per semester in its own format. Consumer agencies should demand two things: that issuer records be reconciled periodically against enrolment data (so a missing 2021 batch is found before a recruitment cycle), and that where an issuer cannot supply a record, the platform offer a verifiable exception slip so the applicant is not blamed for the government's gap. Karnataka's case is not a benchmark; it is the normal shape of a failure in a federated system.

### 2. SEBI lets NRIs and foreign residents complete KYC abroad from 3 December — but the OTP door stays narrow

SEBI's 4 November circular, reported across the business press, takes effect on **3 December 2026**.[^2] Eligible individual persons resident outside India (PROIs) located in Financial Action Task Force (FATF)-compliant countries can now submit KYC digitally from abroad, without being physically present in India, and intermediaries may reuse KYC already held by a SEBI-registered intermediary or a regulator in a financial sector.[^2] Documents must be in English or translated and attested; the KYC must reach the KRA within three working days; and where in-person verification is not possible, **video in-person verification (VIPV) is allowed**, with an authorised official present and the process subject to concurrent audit.[^2]

This is an important correction to an older assumption. Until now, a non-resident had to travel, rely on a cumbersome notarised-and-couriered paper route, or wait. The new framework extends the digital-KYC model that introduced video verification to Indian residents. The final decision rests with the intermediary, who keeps ultimate KYC responsibility including enhanced due diligence.[^2]

What does not change is the dependency on Aadhaar and Indian mobile infrastructure. The KYC stack's identity check still runs through Aadhaar eKYC, eSign through an eSign Service Provider, and OTPs to the Aadhaar-linked mobile number. A person living abroad who has kept an Indian number can proceed; one who migrated their banking, SIM and email to a foreign carrier has to keep a working Indian number purely to prove who they are. Nothing in SEBI's circular addresses that. The video-verification path helps, since it substitutes a human for an OTP in some steps, but the underlying eSign and eKYC rails still assume an Indian SIM. Any policy that exports India's KYC stack to the diaspora should also publish what to do when the Aadhaar-seeded number is no longer reachable from thousands of miles away.

### 3. From 24 December, KYC records are consolidated and portable at the KRA — at the price of more centralised identity data

SEBI's second circular in the window, HO/38/14/(25)2026-MIRSD-POD3 dated **25 November**, takes effect on **24 December** and moves the KYC process from "carry your documents to every intermediary" to "the KRA holds the common record and shares it forward."[^3] Its practical changes matter to anyone with more than one demat or mutual fund account:

- Common supplementary details (income range, occupation, political-exposed-person status, FATCA/CRS) are centralised at the KRA rather than re-collected by every broker.
- A record is marked "validated" only if the KRA verifies every required attribute against official databases, with the current or permanent address verified and PAN-Aadhaar linkage confirmed; validated records become portable across intermediaries.[^3]
- Mobile verification becomes optional where the number is already verified and seeded with Aadhaar.
- If an intermediary downloads a record and no account opens within 21 working days, it must tell the KRA within five working days, and the KRA must delink within two.[^3]
- The provisions apply to individual clients from FATF-compliant countries as well.[^3]

The NSE circular reproducing the direction sets the same 24 December date and confirms the "validated" definition.[^4] The shift is a genuine consumer convenience: fewer forms, fewer duplicate document demand, and a clear path for a record to travel with the investor. It also concentrates more identity data in KRA hands. An investor who moves brokers no longer re-proves every fact, but the KRA now holds the authoritative copy of income, occupation and FATCA data linked to PAN and Aadhaar. The DPDP Act's purpose-limitation and retention requirements apply normally, but there is no obvious public register, no published audit of who has downloaded a record, and nothing resembling a "view my record access" log for the investor. The convenience is welcome; the transparency gap is not.

### 4. The no-show: API Setu's public numbers moved, but no new integration landed in the window

API Setu, MeitY's open-API gateway, is the swap point for the sector features that make the rest of the stack work. Its published figures — 4,500+ APIs and 1,900+ organisations as of NeGD's own DPI page, and a separate NeGD framing paper citing 8,900+ publishers and 10 crore transactions a month — show the growth.[^5] In the seven-day window, however, no new official onboarding announcement, API publication or policy change to the gateway surfaced in PIB releases or MeitY pages reviewed for this edition. The nearest comparable development is in adjacent windows: the PSA's office and DPIIT launched an API integration between the Startup India portal and the I-STEM research-equipment map on 6 November, which is the model the layer is moving toward: one verified attribute about a user (DPIIT recognition) checked automatically at the other portal, and no re-upload of the same certificate.[^6]

That is worth flagging, not to fill a story slot but because the articles in this layer now share a common assumption — that the other side of the connection exists. When API Setu publishes no movement, the practical reader question is whether the pipeline is quiet because no department onboarded or because onboarding happened without public announcement. API Setu's documentation lists onboarded consumers and publishers, and that register is the place to check. The absence of an event is relevant in a layer where the visible product is a document and the invisible product is the API contract behind it.

### 5. Cross-layer connections: eSign is the document layer and the identity layer sharing a door

The layer's identity is best explained by its neighbours. **eSign** is how most digital contracts, loan agreements, KYC forms and authorisations are completed, and its flow is Aadhaar eKYC by OTP or biometric, a one-time digital certificate issued by a licensed Certifying Authority through an eSign Service Provider, and a signed hash returned to the requesting application.[^7] Every new permissionless "sign online" experience therefore inherits the Aadhaar layer's failure modes: SIM swap, a locked or frozen Aadhaar, a multiple-registration flag, and the impossibility of a non-resident signing with an Indian OTP. The SEBI circular makes video verification available at onboarding, but the signature step still routes through Aadhaar in most deployments.

**National Academic Depository** (NAD) is the layer's weakest institutional edge, as Karnataka showed. NAD's legal validity comes from the IT Rules framework, but the system runs on issuers uploading records in a consistent structure. When an issuer declines or publishes per-semester data, the requester has to assemble it, and this is where the workload moves back into a manual queue. The question is whether NAD should evolve from a passive depository into an active verification service that can return a consolidated record or a defensible exception.

**DigiLocker as a verifier, not a storage box**, is the direction the layer is visibly taking: real-estate apps, recruitment portals and financial products accept DigiLocker-fetched records as the issuer's own statement, which is the correct legal position under Rule 9A of the IT Rules 2016. That is a consumer protection win — the document cannot be tampered with in transit — but as KEA shows, it is only a win if the issuer has published the record in the first place.

## Analysis: what to demand of the layer

Three near-term actions would move the layer more than another crore of users:

1. **A published issuer-coverage and freshness register.** For each NAD/DigiLocker issuer, show the academic years and document classes actually pushed, and when the last sync ran. Then a government agency like KEA can know, before calling a tender, whether a record is fetchable, instead of discovering it during verification.
2. **An exception output at the requester.** If an issuer has not published a record, the fetch should return a signed, verifiable "record not available from issuer on date" slip that the applicant can attach to a recruitment or admission file. That protects the candidate from a procedural failure they did not create, and it creates a public count of missing issuers.
3. **An access log for KRA-held KYC.** From 24 December, the KRA holds the investor's consolidated record. The investor should be able to see which intermediary downloaded it, when, and what it returned, in the same way a bank statement shows transactions. The Data Privacy Board and SEBI should require this before the model spreads to insurance and banking.

The layer is doing what it was designed to do: moving documents from paper to verifiable digital records, replacing repeated proof with reuse, and letting the citizen carry the issuer's statement rather than a scan of it. The gaps are not in the idea. They are in the last mile — the issuer who has not uploaded, the signer whose SIM is abroad, the investor who cannot see who read the file. Closing those is the work of the next year.

## Sources

[^1]: Deccan Herald, "Digi marks cards of applicants unavailable, KEA faces testing times," 1 December 2026 — https://www.deccanherald.com/india/karnataka/digi-marks-cards-of-applicants-unavailable-kea-faces-testing-times-4237050
[^2]: Upstox News Desk, "SEBI eases KYC rules for NRIs, OCIs; digital onboarding allowed from December 3," 5 November 2026, on SEBI circular dated 4 November 2026 — https://upstox.com/news/personal-finance/financial-regulations/sebi-eases-kyc-rules-for-nr-is-oc-is-digital-onboarding-allowed-from-december-3/article-203049
[^3]: Livemint, Sheetal Goel, "Opening multiple demat or mutual fund accounts? SEBI simplifies KYC norms: 8 key changes for investors from 24 December," 26 November 2026 — https://www.livemint.com/money/personal-finance/opening-multiple-demat-or-mutual-fund-accounts-sebi-simplifies-kyc-norms-8-key-changes-for-investors-from-24-december-11795659284549.html
[^4]: NSE India, circular reproducing SEBI HO/38/14/(25)2026-MIRSD-POD3 dated 25 November 2026 — https://nsearchives.nseindia.com/content/circulars/INSP77680.pdf
[^5]: NeGD, API Setu page, dpi.global (1900+ organisations, 4500+ APIs) — https://www.dpi.global/globaldpi/apisetu
[^6]: PIB, "Office of the Principal Scientific Adviser and DPIIT Launches API Integration between Startup India and I-STEM Portals," 6 November 2026 — https://pib.gov.in/PressReleaseIframePage.aspx?PRID=2333736
[^7]: Legatio, "Aadhaar eSign Explained: Who Does What, What the Law Says, and How Enterprises Set It Up," position as of October 2026 — https://www.legatio.co/blog/aadhaar-esign-explained-asp-esp-ca

