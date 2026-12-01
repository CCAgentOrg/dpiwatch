---
title: "DPI Deep Dive — Tuesday | December 01, 2026"
date: 2026-12-01T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Tuesday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Tuesday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Tuesday | December 01, 2026

**Focus Layer:** L2 — Payments & Financial Rails: NPCI, UPI, RuPay
**Coverage Period:** November 24 – December 1, 2026

## Executive summary

The payments layer entered the last month of 2026 with four clocks running at once. **NPCI's 30% app cap** reaches its 31 December deadline with PhonePe and Google Pay still at 77.4% of listed-app volume and no notified extension; **the Reserve Bank's consultation on a Stop Switch and channel-level controls** began on 23 November and closes on 14 December, with final rules still unwritten;[^11] **the merchant fee on UPI** remains cleared but unnotified;[^19] and **a new dispute framework** in force since 25 November changes how banks classify excess charges and duplicate debits without promising a single new rupee to any consumer.[^16][^17] Against that, October was UPI's largest month ever — 25.47 billion transactions worth ₹31.53 lakh crore —[^22] and the RBI's annual report put UPI at nearly 86% of India's retail payment volume.[^30] The story of the week is not growth. It is who sets the price of success, and what a consumer can do when the rails get it wrong.

## Key developments

### 1. The app cap returns to the cliff edge, and this time it is tied to a fee that does not exist

NPCI's 30% cap on third-party UPI apps was announced in November 2020 and has now been pushed twice, to end-2022 and then to 31 December 2026. Business Standard reported on 30 November that a third extension is likely and may be announced within days, possibly shorter than the earlier ones, with the decision still tied to the merchant discount rate (MDR) framework that was supposed to justify it.[^7] The latest NPCI app-level data make the problem concrete: in October, PhonePe handled 11.48 billion UPI transactions and Google Pay 8.12 billion, together 77.4% of listed-app volume, down only marginally from 77.8% in September and 81.9% a year earlier.[^19]

Two details matter for consumers. The cap is measured over a rolling three-month window, and an app above it loses the ability to onboard new users, not the ability to serve existing ones.[^19] And compliance now runs into a corporate event: PhonePe has revived IPO plans for a March 2027 listing, and investors are waiting for clarity on both the MDR and the cap before pricing the business.[^10] A concentration safeguard has become a variable in how a private company's shares are valued. That is not automatically wrong, but it means the deadline should be settled in public, with published criteria and a review date, not inferred from a listing timeline.

### 2. RBI's Stop Switch moves from discussion paper to draft rules — and the clock for feedback is short

On 23 November, the Reserve Bank issued seven parallel draft amendment directions proposing preventive safeguards for electronic banking transactions: a **Stop Switch** that disables all future customer-initiated outward debits; per-channel limits a customer can set; default-off digital channels for newly opened accounts; and a voluntary **Trusted Person Mechanism** under which a nominated person approves transfers above a customer-set threshold within one hour.[^11] The draft excludes UPI payments, merchant payments and recurring mandates from the trusted-person step, and keeps incoming credits flowing when the Stop Switch is on.[^12] It also replaces the June 2026 definition of "negligence by a bank" with a ten-item list — failures in authentication, alerts, fraud-reporting channels and customer controls, plus system malfunction and employee collusion — and ties liability outcomes to it.[^13]

These are the first concrete outputs of the RBI's 9 April discussion paper, which proposed lagged credit for transfers above ₹10,000, trusted-person authentication, caps on credits into low-verified accounts, and a kill switch.[^26] The absence of lagged credit from the draft is the choice of a regulator that prefers customer-controlled friction to a blanket delay. For consumers, the argument to make before 14 December is about usability: the controls must be reachable in every bank's app, not only in internet banking, and the negligence list must be judged against evidence a customer can actually produce — alert timestamps, complaint numbers, bank replies. A Stop Switch that takes three calls and a branch visit to activate is not a switch.

### 3. Dispute rules changed on 25 November, but they are a back-office change, not a refund promise

NPCI's UPI Operating Circular 240/2026-27 took effect in its Unified Resolution and Complaint System (URCS) on 25 November. It renames "Wrong Credit Chargeback" to "Wrong Payment – Reversal Request", allows wrong-payment reversal requests and fraud chargebacks for deemed-approved transactions after Transaction Credit Confirmation updates, and standardises reason codes for duplicate or multiple payments (1063), the user being charged more than the transaction amount (1085), cancelled or returned goods (1061), defective or undelivered goods (1062 and 1064), and government revenue collection payments (133). It also lists indicative evidence trails — the customer complaint, the UPI receipt and the purchase bill — for excess-charge claims.[^17][^16]

The honest reading is that the circular moves classification, not entitlement. It creates no new refund eligibility, customer-facing deadline or compensation.[^17] A shopper overcharged ₹100 now has a code that fits her case, but the refund still depends on whether her bank raises it and whether the merchant's bank answers. More consequential for day-to-day mechanics is a second circular, OC 241/2026-27, effective **23 December**, which routes applicable person-to-merchant disputes to the merchant's **payment-service-provider bank** instead of the beneficiary bank, whatever the transaction model. Existing disputes need no re-filing, and NPCI says timelines and compensation rules are unchanged.[^18] The test for 2027 is whether the TAT holds when the PSP bank, the acquirer and the merchant sit in three different entities.

### 4. The merchant fee on UPI is now a single open question, and the statutory case for where it sits has been made

The government cleared a 0.4% MDR on person-to-merchant UPI above ₹2,000 (capped at ₹300, with a flat ₹5 in specified essential sectors and 0.02% in capital markets), and NPCI was to implement it from mid-October. It was deferred past Diwali and had no new date as of late November.[^19] Into that vacuum came a study by Ashish Das of IIT Bombay and Praggya Das, former Adviser-in-Charge at the RBI's Monetary Policy Department, arguing that the Payment and Settlement Systems Act, 2007 does not empower a system provider to set retail charges on merchants; that Section 11(1) procedural clearance "cannot grant NPCI price-fixing jurisdiction"; and that an RBI-set ceiling, after a cost-benefit assessment and public consultation, is the lawful route. They estimate ₹23,100–29,400 crore in cross-subsidy from non-credit-card users to card users in FY26.[^21]

The government's interim position exempts MSMEs below the ₹5 crore GST turnover threshold, which leaves most small shops at zero MDR. The consumer instrument that matters more is surcharging: merchants are barred from passing UPI MDR to consumers, while card costs are embedded in prices and convenience fees are widely charged.[^21] The test is whether the same goods cost the same whichever rail is used. A framework that lets a merchant absorb a UPI fee into the shelf price but forbids a counter surcharge has changed where the cost appears, not who pays it. Before the notification lands, the RBI should publish the cost study and invite comments on both the ceiling and mode-neutral surcharging.

### 5. The rails grew a record month, and a cash market got its rulebook back

October 2026 was UPI's largest month: 25.47 billion transactions worth ₹31.53 lakh crore, the first month to average above ₹1 lakh crore a day.[^22] The RBI's Annual Report shows the underlying trend for FY26: cashless transactions grew 26.8% in volume and 13.2% in value; UPI processed 2,416 crore transactions worth ₹314.2 lakh crore at nearly 86% of retail payment volume; credit-card payments rose to ₹23.6 lakh crore while debit-card transactions fell 20.6% to 1,280 crore.[^30]

On the cash side, the **Cash Withdrawal Transactions through ATMs and PoS Terminals Directions, 2026** (RBI/DPSS/2026-27/478) hit on 27 November, consolidating 17 circulars from 2008–2022. It keeps five free transactions a month at one's own bank, caps charges at ₹23 plus taxes, caps off-us withdrawals at ₹10,000 per transaction, requires banks to alert customers when the free monthly allowance is exhausted, and formalises **interoperable card-less cash withdrawal using UPI authorisation** settled through the National Financial Switch, with PoS cash at ₹2,000 a transaction and a 1% cap on charges.[^24] The **White Label ATM Operators Directions** do the same for non-bank ATMs: ₹100 crore minimum net worth and ICCW with UPI authorisation.[^25] UPI is now both the most common retail rail and an authentication layer for cash. That is a real extension of the DPI to those who still use cash, but it widens the perimeter of identity-dependent payments and turns PIN or biometric lockouts into cash-access failures too.

## Cross-layer connections

This week's controls are being written into the rails the identity layer is re-contracting. The Stop Switch and TPM are issuer-side controls on UPI; merchant disputes now move to the PSP bank; ATMs use UPI to authorise cash. **MuleHunter.ai**, the RBI's mule-account detection tool now used by 26 banks, depends on exactly the KYC and device-binding signals that shape account-level fraud controls.[^26] In parallel, the RBI's **DPIP Smart Registry** has run since August 2025, with an AI/ML risk-scoring phase under way, which the new dispute codes will feed.[^30] Whichever vendor wins UIDAI's 2027 contracts will sit upstream of all of it.

The commerce layer sits downstream. ONDC sellers below the GST threshold will be MDR-exempt in principle; the open question is whether the acquirer delivers the exemption or the platform merely claims it. And the trust layer is where all of it is judged. The RBI's annual report shows bank-reported card, internet and digital-payment frauds collapsing to 293 cases worth ₹29 crore in FY26 from 13,332 cases worth ₹517 crore in FY25,[^30] while the Home Ministry's portal recorded over 53.87 lakh cyber-fraud complaints between 2023-24 and 2025-26[^29] and I4C data put ₹10,178.97 crore lost in the first half of 2026. The two series measure different things: bank returns classify fraud inside regulated entities, the portal records what victims report. A 98% fall in one category does not mean UPI social-engineering fraud has gone away; it means the door has moved from cards to authorised push payments, which the RBI itself still calls a continuing challenge.[^30]

## What to watch in the week ahead

1. **NPCI's 30% cap decision.** An extension with published criteria is defensible; an extension by silence is not. Watch the terms, not the delay.
2. **The 14 December consultation deadline.** The final Stop Switch and TPM design depends on whether consumer responses are visible in the outcome.
3. **Whether the MDR notification lands in December, and on what legal basis.** If the fee begins, the RBI should publish the cost base and a surcharging rule at the same time.
4. **Whether banks expose OC 240/241 to customers.** A back-office reason code is worth little unless the app shows the dispute category and a named owner.
5. **December data.** It will be the first month under a post-deadline regime, and it will decide what the network's next number means.

[^1]: https://rbidocs.rbi.org.in/rdocs/PressRelease/PDFs/PR15481A16A331A8154221B1B3889AD4D0008D.PDF
[^2]: https://www.medianama.com/2026/11/223-phonepe-google-pay-upi-share-october-2026
[^3]: https://gadgetsnow.indiatimes.com/tech-news/how-indian-shoppers-can-dispute-excess-charges-on-upi-payments/articleshow/136150234.cms
[^4]: https://www.credonomics.in/research/watch/npci-upi-dispute-reason-codes-effective-25-november-2026
[^5]: https://www.medianama.com/2026/11/223-upi-p2m-p2p-transactions-october-2026
[^6]: https://www.rbi.org.in/Scripts/AnnualReportPublications.aspx?Id=1469
[^7]: https://www.business-standard.com/industry/banking/mdr-delay-clouds-decision-on-dec-31-deadline-for-upi-market-share-cap-126113001181_1.html
[^8]: https://www.medianama.com/2026/11/223-phonepe-google-pay-upi-share-october-2026
[^9]: https://www.medianama.com/2026/11/223-phonepe-google-pay-upi-share-october-2026
[^10]: https://inc42.com/buzz/phonepe-revives-ipo-plans-eyes-march-2027-listing-at-up-to-15-bn-valuation
[^11]: https://rbidocs.rbi.org.in/rdocs/PressRelease/PDFs/PR15481A16A331A8154221B1B3889AD4D0008D.PDF
[^12]: https://www.sacramentosun.com/news/279450754/rbi-proposes-stop-switch-trusted-person-approval-for-digital-payments-to-curb-banking-frauds
[^13]: https://cybersigmacs.com/blog/rbi-preventive-safeguards-ebt-draft
[^14]: https://indianexpress.com/article/india/why-rbi-proposes-1-hour-delay-for-digital-payments-above-rs-10000-10631340/lite
[^15]: https://www.credonomics.in/research/watch/npci-upi-dispute-reason-codes-effective-25-november-2026
[^16]: https://gadgetsnow.indiatimes.com/tech-news/how-indian-shoppers-can-dispute-excess-charges-on-upi-payments/articleshow/136150234.cms
[^17]: https://www.credonomics.in/research/watch/npci-upi-dispute-reason-codes-effective-25-november-2026
[^18]: https://www.npci.org.in/uploads/UPI_URCS_OC_241_Revision_of_dispute_routing_logic_for_UPI_P2_M_transactions_in_URCS_1c6c076393.pdf
[^19]: https://www.medianama.com/2026/11/223-phonepe-google-pay-upi-share-october-2026
[^20]: https://m.economictimes.com/news/economy/policy/upi-users-subsidising-credit-card-customers-by-up-to-rs-29400-crore-study/articleshow/136268862.cms
[^21]: https://m.economictimes.com/news/economy/policy/upi-users-subsidising-credit-card-customers-by-up-to-rs-29400-crore-study/articleshow/136268862.cms
[^22]: https://www.medianama.com/2026/11/223-upi-p2m-p2p-transactions-october-2026
[^23]: https://www.rbi.org.in/Scripts/AnnualReportPublications.aspx?Id=1469
[^24]: https://taxguru.in/rbi/rbi-issues-atm-pos-cash-withdrawal-directions-2026.html
[^25]: https://legal.economictimes.indiatimes.com/news/regulators/rbi-issues-consolidated-directions-for-white-label-atm-operators/136237817
[^26]: https://indianexpress.com/article/india/why-rbi-proposes-1-hour-delay-for-digital-payments-above-rs-10000-10631340/lite
[^27]: https://www.rbi.org.in/Scripts/AnnualReportPublications.aspx?Id=1469
[^28]: https://www.rbi.org.in/Scripts/AnnualReportPublications.aspx?Id=1469
[^29]: https://www.newindianexpress.com/india/2026/Nov/04/mhas-i4c-warns-banks-fintech-firms-of-ai-powered-cyberattacks-and-machine-speed-fraud
[^30]: https://www.rbi.org.in/Scripts/AnnualReportPublications.aspx?Id=1469
