---
title: "DPI Deep Dive — Tuesday | December 08, 2026"
date: 2026-12-08T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Tuesday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Tuesday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Tuesday | December 08, 2026

**Focus Layer:** L2 — Payments & Financial Rails (NPCI, UPI, RuPay)
**Coverage Period:** December 1 – 8, 2026

## Executive summary

Five clocks ran in the payments layer this week, and not one rang on time. **NPCI's merchant fee (MDR) on UPI** slipped again: a 3 December report put it at 1 April 2027, and a 4 December report tied the timing to five state elections due before March, with no notification in force.[^1][^2] **The 30% app cap** reached the week of its 31 December deadline with PhonePe at 45.1% and Google Pay at 31.9% of October volume, and no NPCI circular extending it.[^3] **The RBI's Stop Switch draft** closed comments on 14 December, with the bank-negligence list still missing the two tools the Supreme Court asked for.[^4][^5] **The Supreme Court** put a 48-hour clock on banks to release frozen fraud money.[^5] And **the RBI's card rulebook** merged 25 circulars into one, making tokenisation the architecture.[^6] Underneath, November was a record month: 24.72 billion UPI transactions worth ₹31.13 lakh crore, 824 million a day.[^7] The story is not that UPI grew. It is that every pricing and safety decision on the rails has been deferred, postponed, or left to a court.

## Key developments

### 1. The merchant fee keeps slipping, and the date now runs through the ballot box

NPCI published the MDR framework on 15 September 2026: 0.4% on eligible person-to-merchant payments above ₹2,000, capped at ₹300, flat ₹5 in essential sectors and 0.02% in capital markets, with P2P and small merchants exempt. It was due on 15 October and deferred two days before launch, citing the festive season.[^1] On **3 December**, the Financial Express reported a 1 April 2027 start, for "a more orderly transition" than a mid-year change. On **4 December**, Business Today reported the timing against "five assembly elections, including Uttar Pradesh and Punjab, due before March."[^2] On **8 December**, this blog's own morning check found the date still unsettled, with industry voices predicting anything from before 31 March to "mid-2027" after the polls.[^8]

NPCI's arithmetic is defensible: about 96% of merchant transactions by volume and 75% by value stay outside the fee, and three-quarters of digital merchants have never seen a UPI payment above ₹2,000. Its projected first-year yield of ₹13,000–15,000 crore against roughly ₹21,000 crore of annual operating cost, almost 80% from merchants above ₹1,000 crore GMV, is a fee on the largest bills, not a broad tax. But a fee whose start date follows election calendars tells us three things. The monetisation decision has been made politically, not technically. The 30% app cap is tied to it, because smaller apps were promised the revenue to grow.[^3] And the legal question is open: an advocate's writ petition challenged the September 14 and 15 notifications, the Supreme Court refused an interim stay on 28 September, and on 3 November NPCI told the court that merchants cannot pass the charge on and that doing so can cost a provider its UPI membership.[^9]

For consumers, three things are true at once and are usually conflated. Your P2P transfers stay free. Merchant payments up to ₹2,000 stay free, with eligible small merchants exempt altogether. And the fee, when it starts, is the first price tag on the high-value, high-margin end of commerce. LocalCircles' October surveys found only 17% of merchants willing to absorb 0.4% and only 14% of users willing to keep using UPI above ₹2,000 if it were passed on.[^10] The argument to make before notification is not whether the network needs revenue but who audits pass-through: NPCI's affidavit forbids it, and without a public complaint channel and a published count of compliance actions, that is a promise without an instrument.

### 2. The 30% cap reaches the cliff edge with no circular and a listing on the horizon

NPCI's 1 December release confirmed 24.72 billion transactions worth ₹31.13 lakh crore in November — up 21% and 18% year on year, with a daily average of 824 million payments worth ₹1,03,764 crore, a higher daily baseline than October.[^7] It did not publish app-wise shares; the latest are October's, with PhonePe at 45.1% and Google Pay at 31.9%, together 77% of listed-app volume, down from more than 85% two years earlier but still well over the line.[^3]

The cap, set in November 2020, was pushed to 31 December 2022 and then by OC-210 dated 31 December 2024 to 31 December 2026.[^11] As of 2 December, the three newest circulars were about dispute codes, P2M dispute routing and the small-merchant scheme; none mentioned the cap. Under the rule as written, only *new sign-ups* are affected, every merchant QR must keep accepting every app, and a new user can link the same bank account to another app. The system is designed so that app concentration costs competition, not access. What changed this week is context: PhonePe has revived IPO plans for a March 2027 listing at up to $15 billion, making the cap a valuation input.[^12] A third extension justified by an unstarted fee and a listing that needs growth leaves the outage risk the cap addresses untouched. An extension with published criteria and a short review date is defensible; extension by silence is not.

### 3. The free end of UPI is shrinking, and the card rulebook moved tokenisation to the centre

The same H1 2026 Payment Systems Report that put UPI at 86.7% of payment volume and 99.8% of all transactions also showed its average ticket falling to ₹1,297 from ₹1,313, IMPS down 19.5%, point-of-sale terminals down 13.5% to 9.92 million, and active wallets up 27.6% to about 1.12 billion.[^13][^14] More of UPI is low-value, fee-free traffic. That is the cost argument for MDR, and the warning against getting it wrong: a fee on the biggest bills collects from the point where a consumer can move to a card. The LocalCircles merchant survey found 41% of merchants willing to bear no MDR at all; the 2027 test is whether the cheapest rail stays the default at the counter.

On the card side, the **Digital Payments (Card-based Transaction) Directions, 2026** (RBI/DPSS/2026-27/477), issued **27 November**, integrated 25 circulars from 2011 to 2024 and took effect immediately.[^6] Credit-card issuers can no longer strike network-exclusivity deals and must offer eligible customers a network choice at issue and renewal (issuers with ≤10 lakh active cards excepted). Token service providers need explicit, non-selected consent, cannot charge for tokenisation, and must have an annual CERT-In-empanelled audit with a copy to the RBI. For card-not-present payments, only issuers and networks may store the card number; everyone else keeps the last four digits. Debit-card MDR ceilings stay unchanged.

This is an L2 story because tokenisation is now the default architecture for cards, and its audit-and-reporting regime applies to the same companies that run UPI storefronts. A merchant that tokenises cards and accepts UPI sits on one data spine, and the RBI is treating the card scheme and the token provider as one security perimeter — the right model, since a token breach is a card breach on the same rails. The risk is capacity: CERT-In-empanelled auditors are scarce, and the same pool was told on 4 December to plan post-quantum migration.[^15] Audit season now collides with crypto-migration season.

### 4. The Supreme Court wrote 48 hours into the fraud-recovery path, and the RBI's draft still has the gap

In the digital-arrest case (*SMW(Crl) No. 3/2025*), Justices Joymalya Bagchi and V Mohana directed on **30 November** that banks release money frozen or marked as lien in cyber-fraud investigations to victims **within 48 hours** of receiving a refund or release order from a competent authority — unless the bank records specific reasons in writing and communicates them to that authority.[^5] The bench also asked the RBI to consider adding **suspicious-transaction identification and velocity checks** to its bank-liability amendments. The amicus, N S Nappinai, called those checks a 2023 mandate; the RBI's 23 November draft lists ten bank failures and contains neither phrase. Comments close on **14 December**, and the Attorney General told the court notifying the final rules "may require a week or two."[^5]

The numbers make this urgent. The Finance Ministry told the Rajya Sabha in July that India reported over 5.83 lakh digital payment fraud cases involving ₹3,588.22 crore between FY22 and September FY26, with only ₹238.83 crore recovered — roughly one rupee in fifteen.[^16]

The 48-hour clock is remediation, not prevention, and it depends on a competent authority issuing a release order first. The consumer rules that matter from **1 January 2027** come from the RBI's 24 June amendment directions: a wider definition covering payments made under coercion, zero liability where the bank was negligent, zero liability for third-party breaches reported within five days, a once-in-a-lifetime compensation of 85% of net loss capped at ₹25,000 for gross losses up to ₹50,000, and a 45-day domestic complaint resolution limit.[^17] The compensation is modest and lasts one year; the liability framework is the real change. Whether it works turns on how "customer negligence" is applied — specifically whether a frightened pensioner who shares an OTP after a police impersonation call is treated as negligent. Making velocity checks part of due diligence, as the court asked, helps, because it turns detection into a bank duty rather than an incident the customer created.

### 5. E-cheques, cardless cash and an eleven-country footprint

The RBI's Payment Systems Report also sketched the **e-cheque**: a truly digital instrument, unlike Cheque Truncation System scans, that lets a beneficiary claim funds within a defined window while keeping the deferred, person-to-person pull of paper.[^18] Cheque volume fell to 270 million in H1 2026 but value rose to ₹38 lakh crore — courts, security deposits and loan disbursements still run on paper. The deferred pull also matters because UPI deliberately retired collect requests as a social-engineering vector.

Cash access is following the same rails. The RBI's 27 November cash directions consolidated 17 circulars and formalised interoperable cardless cash withdrawal through UPI authorisation on the National Financial Switch, with the White Label ATM Directions following the same logic.[^19] Add the November release's 11-country footprint — Uzbekistan the latest after Singapore, UAE, France, Mauritius, Nepal, Bhutan, Qatar, Sri Lanka, Cambodia and Greece — and UPI has moved from a domestic retail app to an authentication layer, a cash layer and an export.[^7]

## Cross-layer connections

Payments are being sealed to identity this quarter. The Stop Switch and trusted-person mechanism are issuer-side identity checks on UPI; ATM cardless withdrawal uses UPI auth; tokenisation binds the card to a device bound to an Aadhaar-backed account. Any change in UIDAI's stack lands on payments as a change-out or an outage. The commerce layer is downstream: ONDC's seller-fee exemptions depend on the acquirer carrying the right merchant tag, credit on UPI and RuPay-on-UPI credit cards (HDFC revived its Pixel card on 2 December) use the same rails and fee schedule, and NPCI's Vyapaar Saksham scheme — 5% of MDR funding ₹300 QR codes and ₹750 soundboxes for small merchants in Tier 3–6 towns — collects nothing until MDR starts.[^20][^21] And the trust layer judges all of it: a fee designed to fund a network whose disputes are still moving to a new PSP bank, and whose victims wait on a 48-hour clock that begins upstream, is only as good as its enforcement.

## What to watch in the week ahead

1. **The 14 December Stop Switch deadline.** The final rules should adopt the Supreme Court's velocity-check demand or say why not.
2. **NPCI and the 30% cap.** Thirty-one December is a Wednesday: a circular, or its absence, defines 2027. Publish October and November app-level data first.
3. **Whether an MDR notification lands before January**, and on what statutory basis, with what pass-through enforcement.
4. **Card migration.** Issuers with under 10 lakh active cards are the test for network choice; token providers, for CERT-In audit capacity.
5. **January UPI data** — the first read on Q4 behaviour after the fee debate, before any fee exists.

[^1]: https://www.financialexpress.com/money/upi-mdr-rollout-likely-from-april-1-4400809
[^2]: https://www.businesstoday.in/latest/economy/story/mdr-on-upi-likely-to-come-after-up-elections-heres-what-we-know-571167-2026-12-04
[^3]: https://inc42.com/buzz/npci-likely-to-defer-upi-market-cap-deadline-amid-mdr-uncertainty-report
[^4]: https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64026
[^5]: https://www.thetechbag.com/blog/supreme-court-48-hours-release-frozen-fraud-money
[^6]: https://www.techpolicylaw.org/updates/india-rbi-consolidates-25-card-payment-circulars-into-one-set-of-directions-effe
[^7]: https://www.thehindu.com/business/Economy/upi-transactions-ease-from-festive-high-to-3113-lakh-crore-in-november/article71764209.ece
[^8]: https://www.bhaskarenglish.in/business/news/upi-charges-implementation-timeline-india-election-update-139916200.html
[^9]: https://www.techpolicylaw.org/updates/supreme-court-refuses-to-stay-upi-merchant-charge-presses-centre-on-whether-it-i
[^10]: https://m-www.localcircles.com/a/press/page/upi-mdr-consumer-survey
[^11]: https://ismartanji.com/upi-30-percent-cap-phonepe-google-pay
[^12]: https://inc42.com/buzz/phonepe-revives-ipo-plans-eyes-march-2027-listing-at-up-to-15-bn-valuation
[^13]: https://timesofindia.indiatimes.com/business/india-business/rbi-plans-digital-e-cheques-that-work-electronically-from-the-start-allowing-beneficiaries-to-claim-funds-within-a-specified-time-window-and-retaining-the-essential-features-of-conventional-cheques/amp_articleshow/136319795.cms
[^14]: https://www.bignewsnetwork.com/news/279475071/digital-payments-account-for-998-pc-of-transactions-in-h1-2026-as-upi-dominates-rbi
[^15]: https://www.cert-in.org.in/PDF/CIAD-2026-0063.pdf
[^16]: https://inc42.com/buzz/sc-asks-banks-to-release-frozen-cyber-fraud-funds-in-48-hours
[^17]: https://www.moslegisreview.com/blogs/when-the-fraudster-calls-what-the-rbis-2026-digital-fraud-directions-change-for-bank-customers
[^18]: https://www.indiafintech.org/2026/12/01/rbi-payment-systems-report-upi-growth-e-cheque
[^19]: https://dpiwatch.cashlessconsumer.in/posts/2026-12-01-dpi-deep-dive-tuesday/
[^20]: https://www.cnbctv18.com/business/finance/npci-notifies-upi-vyapaar-saksham-scheme-to-push-small-merchant-acceptance-to-be-funded-from-upi-mdr-20032322.htm
[^21]: https://www.facebook.com/HDFC.bank/posts/meet-hdfc-bank-pixel-rupay-credit-card-customizable-features-cashback-benefits-a/1706107374212364

*Written on 8 December 2026 from official directions, court records and dated press reports. The MDR start date remains un-notified; items attributed to reports are not policy until NPCI or the RBI publishes them.*
