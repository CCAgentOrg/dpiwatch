---
title: "DPI Deep Dive — Tuesday | December 15, 2026"
date: 2026-12-15T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Tuesday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Tuesday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Tuesday | December 15, 2026

**Focus Layer:** L2 — Payments & Financial Rails (NPCI, UPI, RuPay)
**Coverage Period:** December 8 – 15, 2026

## Executive summary

Five things moved inside the payments layer this week and not one of them settled a price. **NPCI signalled a third extension of the 30% app cap** ten days before the deadline, with no implementation guidelines issued to a single app or bank.[^1] **A Primus Partners and CUTS International report** put the merchant-fee arithmetic in public: ₹11,000–24,500 crore a year, and up to 14% of a small shop's profit once GST is counted.[^2][^3] **The RBI's AI guidance** gave customers a right to a human and an explanation — inside a voluntary document with no new forum to enforce either.[^4] **Banks began telling customers that SMS alerts on payments of ₹500 or less stop from 1 January**, the same date the tougher fraud-liability rules start.[^5] And on **13–14 December** Azure Storage failed across multiple regions, IndiGo cancelled about 12% of its flights, and Kotak's UPI went down with it; nobody has said how many Indian payment systems were sitting on that storage.[^6]

The pattern is the same in all five. The institution has the number, the regulator has the power, and the person at the counter is handed a change of behaviour with no measurement attached to it.

## Key developments

### 1. The 30% cap becomes a derivative of a fee that has not started

On **10 December**, Moneycontrol reported that NPCI is likely to extend the 30% market-share cap on UPI apps again, this time for a shorter period than the two-year reprieve granted on 31 December 2024, on the expectation that merchant-fee (MDR) revenue will strengthen smaller players.[^1] Two things in that sentence matter more than the extension itself.

The first is administrative. The current deadline is **31 December 2026**, and NPCI has not issued implementation guidelines to apps or banks, which the report notes makes enforcement inside three weeks impractical.[^1][^7] ET Now had reported the same deferral on 30 November, with sources explaining that compliance would need heavy investment by new entrants and awkward onboarding caps at the big apps.[^8] A rule deferred twice, with the second deferral announced in press rather than by circular, is not a rule; it is a preference. The cap was set in November 2020 to stop one or two apps from owning the network's volume. In October, PhonePe held 45.1% and Google Pay 31.9% — 77% together, down from about 85% two years ago, and both still above the line.[^9]

The second is causal, and worse. The cap is being parked because a fee is coming; the fee is being parked because elections are coming; and the smaller apps that were promised that fee revenue to grow on — Paytm, Navi, CRED, super.money — are being asked to trust a sequence in which nothing has happened in the announced order.[^1][^10] For a consumer this is an outage risk, not a market-share curiosity: concentration is what made the recurring "which app is down" morning routine possible, and the cap was the only instrument aimed at it. If NPCI extends, it should say what a shorter extension is *for*, publish app shares monthly rather than retroactively, and name the review date. Extension by silence keeps the valuation story intact for the leaders and leaves the network exactly as concentrated as it was.

### 2. The merchant fee, priced from outside the building

The most useful document of the week came from outside NPCI. On **8 December**, Primus Partners and CUTS International published an assessment of the announced 0.4% MDR on person-to-merchant UPI above ₹2,000 (capped at ₹300): annual collections of **₹11,000–24,500 crore**, or five to twelve times the ₹2,000 crore grant the Centre budgets to keep UPI free.[^2][^3]

The distributional finding is the one to hold on to. A 0.4% line item reads trivial until you put it against a shop's margin rather than its turnover: the report estimates the fee could consume **1–12% of profits** across the scenarios it modelled, and close to **14%** once 18% GST is added for businesses that cannot claim input credit.[^3] Business Today's framing — ₹2 to process a payment, ₹40 in charges — is the same arithmetic at a ₹10,000 bill.[^11] Mint's reading is sharper: the fee could wipe out the very ₹2,000 crore the government expects to save by withdrawing the subsidy.[^12] NPCI's own projection has been ₹13,000–15,000 crore; brokerages have run ₹10,000–30,000 crore.[^12]

The report's warnings describe behaviour payments researchers have watched for a decade. A fee band starting at ₹2,000 invites **transaction splitting**; a fee on merchant payments invites **personal UPI IDs used for business**, which are free; and a fee at the top end invites a **shift back to cash**, costing the system the digital trail small firms use to prove cash flow for credit, and costing the exchequer the GST that trail supports.[^3] Its recommendations are testable: exempt businesses with turnover up to ₹40 lakh, keep charges proportionate to actual processing cost, put a **reporting button inside UPI apps for customers charged extra**, and publish the ecosystem's costs and performance regularly.[^2][^3] Only the third directly protects a consumer, and it is the only one verifiable by counting complaints. If MDR is notified for 1 April 2027 — still the reported intent, still un-notified — the compliance question is not whether NPCI forbids pass-through, which it already told the Supreme Court it does, but whether anyone will publish how many providers were penalised for doing it.[^10]

### 3. Alerts get quieter on 1 January, just as liability gets louder

Over 8–9 December, SBI, HDFC Bank, ICICI Bank, Kotak, Axis, IndusInd and Canara were reported to be moving away from **SMS alerts for electronic transactions of ₹500 or less**.[^5] HDFC's cut-off is 1 January 2027 for UPI, ICICI's is 7 January, and Canara keeps SMS only for debits above ₹200 and credits above ₹500.[^5] The cause is the RBI's June amendment directions, which from 1 January make instant SMS mandatory only for transactions **above ₹500**, leave smaller-value SMS to each bank's internal policy, bar any charge for them, require **email alerts for every electronic transaction wherever an email is on file**, and require each alert to carry the account or card number, amount, date, time, channel and beneficiary.[^13][^14]

Two things are being conflated in the coverage. The RBI did not order banks to stop texting; it stopped making them, and simultaneously banned the ₹15–18 a quarter that banks had been charging for compliance messages — roughly ₹300 crore of annual fee income for large lenders, which is the actual reason small-value SMS is being switched off.[^5][^13] The timing is what should worry a customer: the same directions shift the **burden of proving customer negligence onto the bank**.[^15]

Alerts are the only fraud signal most people see in real time, and small-value drains are standard reconnaissance for a bigger one: a ₹10 test debit, a ₹49 subscription, then the real pull. Email is a weaker channel — registered less often than mobile numbers, opened later, frequently a decade old. A bank that defaults small-value SMS to off is removing the tripwire at the moment it is handed a stronger defence if it can show the customer missed something.

The week supplied its own evidence of how thin the alert layer is. On **12 December** HDFC Bank told customers that "due to a technical error" some had received **repeat transaction alerts for November 2026**, and that these indicated no new transactions.[^6] A false alert is an annoyance; a missing one is a claim denied. Only published alert-reliability data would tell us which is happening, and no bank publishes it.

### 4. The RBI's AI guidance lands inside the payments stack

On **10 December** the RBI issued the **Guidance on Responsible Adoption of Artificial Intelligence in the Financial Sector, 2026** (RBI/2026-27/327), a voluntary, principle-based framework that applies to everyone in the AI value chain supporting RBI-regulated activity — banks, NBFCs, fintechs, technology service providers and model developers.[^16][^4]

The consumer-facing provisions are unusually concrete for a voluntary document. Where a customer interacts with an AI system, the entity should say so; where AI **materially influences a decision**, the customer should get an understandable explanation of the principal factors, at a level of detail proportionate to the decision's significance; customers should have access to **appropriate human assistance** and a choice of **conventional, non-AI channels**; existing grievance mechanisms should extend to AI-assisted decisions; and errors by generative systems should be treated consistently with human errors — closing off "the system did it" as a defence.[^17][^18] It also asks boards for an approved AI strategy, risk tiers, capped agent autonomy and kill switches, and states that an entity remains accountable for outcomes from third-party AI regardless of what its vendor contract says.[^4][^19]

For the payments layer this is not abstract. AI sits in transaction scoring, mule detection, chargeback triage, merchant underwriting on UPI data and the chat layer where customers now dispute failed payments. Every one of those is a place where a decision about a person's money can be made by a model, and where the person has, until now, had no right to be told a model was involved. The gap is remedy: the DPDP Board hears data breaches, the RBI Ombudsman hears service failures, and no forum yet hears "your model declined me and won't say why". Good principle, no instrument.

### 5. When Azure Storage fell, UPI fell with it

On **13 December** a subset of Microsoft's Azure Storage failed across multiple regions; Microsoft traced it to the Host Agent that manages the servers behind Azure Storage, which kept crashing, with signs of memory corruption possibly linked to a recent configuration change.[^6] The civil aviation ministry said about **12% of IndiGo's scheduled flights** were cancelled the next day, that its systems were back online and that it would ensure full refunds.[^6] Kotak Mahindra Bank posted at 10:29 pm on 13 December that Net Banking, the new Kotak app, Kotak 811 and **UPI payments** were affected, and its replies described an outage across UPI, mobile banking, net banking and ATMs.[^6] The bank has not said whether the cause was that morning's "scheduled maintenance on certain critical systems" or Microsoft. Downdetector India logged 12,444 WhatsApp, 6,920 Instagram and 723 Facebook reports that morning, plus complaints about Jio, Airtel and UPI; no company linked them officially to Azure.[^6]

The aviation ministry issued an advisory within hours. On the payments side there is no equivalent disclosure — not the number of banks, PSPs or UPI apps serving from the affected regions, not whether failover worked, not the value of failed transactions. The RBI's outsourcing directions require exactly this analysis on paper: concentration risk, exit plans, board sign-off. This was the first public test of that paperwork at national scale, and no supervisor has said what it found.

Kotak is the awkward case. The RBI barred it from onboarding customers online in April 2024 over IT deficiencies and later lifted the restriction; a bank with that history owes the clearest possible account of a multi-channel failure.[^6] When the fee debate is settled and the cap is extended again, the question a customer asked on 14 December will still be unanswered: if the cloud goes, does my money still move?

## Cross-layer connections

Payments are now re-keyed, re-priced and re-plumbed from four other layers at once. **Identity (L1):** UIDAI's Circular 12 of 2026 gives authentication service agencies until **15 January 2027** to move to post-quantum key establishment over TLS 1.3; every bank and PSP reaches CIDR through an ASA, so a botched re-key is a payment-authentication outage on a five-week fuse.[^20] **Data exchange (L3):** the RBI's 4 December statement extends the Account Aggregator framework to joint and business deposit accounts, with AA interoperability due by 31 December 2026 — the same consent plumbing that will price credit for the merchants the MDR report is worried about.[^21] **Commerce (L4):** a CGA office memorandum of 30 November, reported on 8 December, asks ministries to enable **RuPay credit card on UPI** across GST, CBDT, Passport Seva, Railways, NPS, NHAI, India Post and Customs portals — a new fee surface on tax payments and a new way to borrow at the counter.[^22] **Trust (L7):** on 11 December CERT-In was reported to have flagged vulnerabilities on the web portal of Navi, a UPI app named as an intended beneficiary of MDR revenue, ahead of its listing.[^23]

Read together: the layer is adding payment methods faster than it is adding ways to see whether they work. A cap that moves by rumour, a fee priced by consultants, a de-alerting of small transactions, an AI regime without a forum, and a cloud failure with no impact statement are five versions of the same missing artefact — a published, checkable number about what happens to a person's money.

## What to watch

1. **31 December** — whether the 30% cap is extended by circular, and on what review date.
2. **1 January 2027** — first week of the ₹500 alert threshold and the new fraud-liability regime, together.
3. **The MDR notification** — still not issued; 1 April 2027 is a report, not a date.
4. **15 January 2027** — ASA post-quantum deadline, and whether UIDAI publishes a readiness list.
5. **Any RBI statement on the December cloud failure** — the number of payment systems affected, if it ever exists.

[^1]: https://www.moneycontrol.com/technology/npci-likely-to-extend-upi-market-cap-deadline-again-article-14100188.html
[^2]: https://www.freepressjournal.in/business/upi-mdr-could-generate-24500-crore-annually-but-small-businesses-need-safeguards-report
[^3]: https://indiatechnologynews.in/proposed-upi-mdr-could-generate-up-to-%E2%82%B924500-crore-annually-but-risks-burdening-small-merchants-primus-partners-and-cuts-international
[^4]: https://www.tribuneindia.com/news/business/rbi-issues-ai-framework-for-financial-sector-signals-possible-regulations-as-adoption-grows
[^5]: https://www.business-standard.com/finance/news/banks-stop-sms-alerts-transactions-500-or-less-january-2027-rbi-notice-126120900222_1.html
[^6]: https://www.medianama.com/2026/12/223-azure-outage-indigo-meta-kotak-hdfc-disruptions
[^7]: https://www.freepressjournal.in/business/npci-likely-to-extend-30-upi-market-share-cap-deadline-again
[^8]: https://www.etnownews.com/news/upis-30-cap-may-face-another-delay-as-npci-weighs-mdr-article-156648011
[^9]: https://www.newsbytesapp.com/news/business/npci-considering-delay-of-upi-30-cap-past-december-2026/tldr
[^10]: https://dpiwatch.cashlessconsumer.in/posts/2026-12-08-dpi-deep-dive-tuesday/
[^11]: https://www.businesstoday.in/latest/economy/story/rs-2-to-process-rs-40-in-charges-is-the-proposed-upi-fee-disproportionately-high-571790-2026-12-08
[^12]: https://www.livemint.com/technology/upi-merchant-fee-risks-wiping-out-2-000-crore-subsidy-saving-report-primus-partners-cuts-international-mdr-gst-npci-11796717432306.html
[^13]: https://www.ndtv.com/business-news/no-bank-sms-for-payments-below-rs-500-what-changes-from-january-2027-12444285
[^14]: https://thelivingdraft.com/finance/bank-sms-alert-rules-500-rbi
[^15]: https://bfsi.eletsonline.com/hdfc-bank-upi-sms-alerts
[^16]: https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13782&Mode=0
[^17]: https://www.thehindubusinessline.com/money-and-banking/rbi-asks-lenders-to-offer-non-ai-channels-under-responsible-ai-framework/article71800210.ece
[^18]: https://www.econiti.org/daily-news/2026-12-11/2026-12-11-rbi-draft-guidance-responsible-ai-financial-sector
[^19]: https://www.policyedge.in/p/rbi-issues-voluntary-ai-guidance-for-financial-services-keeps-firms-accountable-for-customer-outcomes
[^20]: https://government.economictimes.indiatimes.com/news/digital-india/uidai-mandates-post-quantum-security-upgrade-for-aadhaar-authentication-sets-january-15-deadline/136713622
[^21]: https://stablecoininsider.org/rbi-account-aggregator-joint-business-accounts
[^22]: https://m.economictimes.com/wealth/save/bill-payments-through-upi-linked-rupay-credit-card-government-wants-ministry-and-department-portals-to-offer-this-payment-facility/articleshow/136587449.cms
[^23]: https://www.medianama.com/2026/12/223-navi-ipo-risk-factors-cert-in/

*Written on 15 December 2026 from official directions, regulatory circulars and dated press reports. The MDR start date remains un-notified; the 30% cap extension is reported, not published; items attributed to reports are not policy until NPCI or the RBI issues them.*
