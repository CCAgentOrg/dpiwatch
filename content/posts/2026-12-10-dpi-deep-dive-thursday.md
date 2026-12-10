---
title: "DPI Deep Dive — Thursday | December 10, 2026"
date: 2026-12-10T08:30:00+05:30
draft: false
tags: ["DPI", "Deep Dive", "Layer: Thursday"]
categories: ["DPI Deep Dive"]
description: "Weekly analysis of Thursday layer in India's Digital Public Infrastructure"
---

# DPI Deep Dive — Thursday | December 10, 2026

**Focus Layer:** L4 — Commerce & Logistics: ONDC, GeM, public procurement, e-commerce rails
**Coverage Period:** December 3–10, 2026

## Executive summary

The commerce layer spent the week showing what tells the truth about infrastructure and what doesn't. GeM marked a decade with cumulative GMV of ₹18.4 lakh crore and ₹5 lakh crore of orders in FY 2025–26, with micro and small enterprises at 68% of orders.[^1] ONDC published its FY27 second-quarter report — and its grievance dashboard stopped being invisible: 3,105 complaints since 2024, all 267 filed this year marked resolved.[^2][^3] Against those milestones, the defining event was a breakdown. The National Informatics Centre's tender stack went down on November 28 and took close to a fortnight to settle, leaving Tamil Nadu bidders looking at roughly ₹6,000 crore of tenders they could not open.[^4][^5][^6]

Three lessons run through the week. The parts of the commerce layer that are measured are the parts that are functioning: procurement has volumes that can be printed, and ONDC has discovered its complaints can be. The parts that function on paper can still fail on the day: a portal is a single point of failure for every bidder in a state, and "tenders will be extended" is not an alternate arrangement. And where an open network works, the reason is now visible — small fleet operators took 16.4% of network orders in a quarter, up from 3.5%, because a seller app could call a logistics provider it had never negotiated with.[^2] Interoperability is no longer a slogan; it has a number.

## Key developments

### 1. GeM at ten: ₹5 lakh crore in a year, and the small seller's share

On December 7 the Commerce Ministry announced GeM had crossed ₹18.4 lakh crore cumulative and more than ₹5 lakh crore of procurement in FY 2025–26.[^1] The anniversary data explains why that matters: the first ₹10 lakh crore of cumulative buying took more than eight years; the second took under two.[^7] Annual GMV rose from ₹422 crore in FY 2016–17 to over ₹5 lakh crore in each of the last two years, and the first four months of FY 2026–27 alone produced ₹1,47,888 crore.[^7]

The inclusion figures are the consumer-relevant part. In FY 2025–26, MSEs were 68% of orders and 47.1% of GMV; 11 lakh-plus MSEs won over 51 lakh orders worth ₹2.36 lakh crore, up more than 20%. Women-led enterprises — over 2.1 lakh of them — took orders worth ₹28,000 crore-plus, up nearly 28%; SC/ST enterprises over ₹6,000 crore; startups over ₹19,000 crore, up 36%. State procurement grew 38.3%.[^1] GeM says it uses machine learning to validate catalogues, score bid health and flag abnormal pricing, collusion and order-splitting.[^1] Over the decade, primary buyers went from 1,707 to 1.37 lakh and sellers from 3,339 to 25.45 lakh; MSEs fulfilled ₹9.07 lakh crore, 45.6% of cumulative GMV.[^7]

The real achievement is not size; it is that the small seller is no longer the exception. What to watch is the complaint lane. Collusion detection and bid-health scores are only as good as the action they trigger, and GeM publishes no series on how many alerts led to suspension, how many defective-supply complaints closed, or how long a small seller waited to be paid. For a shopkeeper who just won a government order, the number that matters is days-to-payment, not the crore figure at the podium. GeM has the data; it should print it.

### 2. ONDC's quarter: the networks that solve a cost problem are the ones growing

ONDC's FY26–27 second-quarter report, published this week, marks a deliberate turn away from chasing consumer e-commerce towards frictions the market will not fix.[^2] The numbers are testable:

- **Kirana restocking (DigiDukaan)** reached 21,000+ retailers across Hyderabad, Jaipur and Mumbai, up from about 12,000 the previous quarter, with 600+ brands. In Hyderabad, 16,000 retailers are live, repeat ordering held at 73–78% month on month, and 40% of surveyed retailers hold less stock because of it. Paytm's merchant app carries the service; HUL, ITC and Colgate are integrating.[^2]
- **Logistics** became, in ONDC's words, the country's largest source of hyperlocal delivery supply. 40+ small and micro fleet operators have been digitised, and their share of network orders rose from 3.5% to 16.4% in one quarter. India Post went live for intercity delivery and has eight warehouses for producer groups in Gujarat, Tamil Nadu and Madhya Pradesh, with 50 planned by March 2027.[^2]
- **Public transport** is where the network is most visible: daily bus and metro ticket sales grew from 3.7 lakh to over 5 lakh, about 30% of all digital ticketing in those segments runs on ONDC, and 40+ apps sell tickets. Delhi Metro sells 22.4% of network transit tickets in the period shown; the top five apps take 77.6% of the app-side split.[^2]
- **Financial services** crossed into the mainstream: 10,500 loans worth ₹81 crore, more than half from lenders serving new-to-credit and thin-file borrowers, with 11% to borrowers with no prior credit history. Mutual-fund investing reached 30 asset managers, 126 distributors, ₹239.5 crore in assets and 7 lakh investors, about 75% from Tier 2 and smaller cities.[^2]

The pattern is the same throughout: each participant has a cost problem — a kirana with cash tied in stock, a fleet with vans and no dispatch system, a metro integrating every ticket app separately, a lender with no route to first-time borrowers — and a shared rail removes the need for private deals. Where the friction was "find a cheaper tomato", ONDC has struggled; retail orders fell from 6.1 million in August 2024 to 3.76 million a year later, and ONDC had not released monthly transaction data since at least August 2025.[^8] This quarter's report does not restore that series.

That is the accountability hole. ONDC is a Section 8 company, not a public authority, so it sits outside the Right to Information Act.[^8] Its quarterly report and consultations are now the only regular public account of a network built on public policy. If it wants to be judged as infrastructure, it should publish monthly category volumes the way NPCI publishes UPI statistics. A number that appears only when it is flattering is marketing, not statistics.

### 3. ONDC's complaint dashboard turns 267 complaints into a statement about the rails

On December 7 ONDC's public complaints page updated its counters for the first time this desk has seen them run: 1,254 complaints in 2024, 1,584 in 2025, 267 to date in 2026, 3,105 in all. Every 2026 complaint is marked resolved — zero in progress, zero pending on the customer. The page says a complaint is closed "with resolution or due to unavailability of required information for 15 days."[^3]

The positive first: ONDC now enforces the path the e-commerce rules already require. Every complaint starts with the buyer app, which owes a ticket and a promised timeline; escalation is allowed if the app is silent for 48 hours, misses that timeline, or the complaint runs past 30 days — the Consumer Protection (E-commerce) Rules 2020 ceiling. The network publishes grievance-officer contacts for every buyer app with more than 10,000 orders.[^3] That is more transparency than most marketplaces offer.

The problem is the denominator. 267 escalations a year is small against a network that passed 500 million cumulative orders in July 2026.[^9] It is also unreadable, because the dashboard gives a raw count and no rate, no category, no median resolution time, and no split between complaints fixed on the merits and ones closed because the customer did not respond in 15 days. A bucket that merges "we fixed it" with "we gave up on you" reproduces, in miniature, the opacity the network says it exists to replace. Publish median days to resolution, the share of time-out closures, and complaints per 10,000 orders — a counter becomes evidence.

There is a second gap the counter does not address: who is on the hook. One ONDC order can touch a buyer app, a seller app, a logistics provider and a payment rail, each a separate entity. The page says the buyer app must work with the others; it does not say who refunds when the seller app has shut and the logistics provider says the parcel was delivered. That is what an entity-level complaints register would answer.

### 4. The tender stack fails: ten days without tntenders.gov.in, and a correction still missing

The week's biggest commerce failure was not commercial. Tamil Nadu's e-procurement portal, tntenders.gov.in, went down on November 27 and returned on December 7 with a revamped interface and a notice that bids closing that day would be extended.[^5] It was not a Tamil Nadu event: the portal runs on NIC's GePNIC software, the same platform behind the central procurement portal, the PSU e-tender site, the defence and PMGSY portals and state portals, which have shown the same "emergency situation… under maintenance" notice since November 28.[^4][^10] By December 8–9 the centre, Kerala, Jammu & Kashmir, Chandigarh, Assam, Haryana, Himachal Pradesh, Maharashtra and others were reported back; Arunachal Pradesh, Lakshadweep, Manipur, Mizoram, Nagaland, Sikkim and the defence portal still showed the maintenance page.[^11][^12]

The bidder's experience is what makes this a consumer story. Departments kept publishing notices in newspapers — Highways, Public Works, Municipal Administration, the State Housing Board — pointing contractors to a site that would not open. Tamil Nadu contractors put the stalled pipeline at around ₹6,000 crore, and small contractors, wholly dependent on the platform, were hit hardest.[^6] Deadlines moved; the information about them did not travel, because bidders were told to "check online" at a department desk whose advice depended on the portal. The Housing Board did the right thing first, extending its consultancy deadline to December 10 and citing the outage; wider extensions came only when the site did.[^5][^6]

The missing correction is the one that matters: nobody has explained what happened. NIC, under MeitY, has published no cause, and neither the ministry nor NIC had answered queries on whether it was a cyber incident as of December 7.[^4] A platform a state's whole public-works pipeline depends on can be down for ten days without a post-incident account, leaving a bidder with screenshots of a maintenance notice and an email before closing time.[^10] That is not a system-malfunctioning process; it is improvisation.

An institutional fix costs far less than a rewrite. Contract, bank guarantee and FDR validity dates do not move when the portal does, so a ten-day outage pushes every affected deadline towards the week guarantees expire. A published incident register — start and end time, portals affected, tenders extended, days added — would let bidders and auditors reconstruct the event and give the System Malfunctioning Process an evidence base. NIC has run GePNIC for a decade; the logbook is overdue.

### 5. The infrastructure underneath: India Post, first-time credit and who pays for the rails

Two quieter developments complete the picture. India Post's arrival on ONDC is structural for the producers whose goods must physically leave a village: a post office already there, turned into a fulfilment point, needs no new capital from the farmer or artisan.[^2] ONDC Exports, built with DGFT and the export councils, is in its build phase; it rests on DGFT's August 2026 Exporter-on-Record and Seller-on-Record model, under which a registered exporter buys from Indian sellers against confirmed overseas orders, pays them within seven days and handles the foreign paperwork.[^2][^13] If it works, the producer's problem shifts from "sell to an aggregator" to "find a buyer abroad" — a better problem.

Then there is who pays. At the Global Technology Summit on December 3, ONDC's MD and CEO, Vibhor Jain, set out the fee philosophy: not for profit, no cost passed to beneficiaries, fees not tied to order value, no "rent-seeking behaviour", and no charge on agriculture or the Kisan and Karigar segments.[^14] The practice is less settled: ONDC announced a ₹1.50 fee on seller apps for transactions above ₹250 in December 2024 and has postponed it twice.[^14] On this quarter's evidence, that fee will be built into a kirana restock and a metro ticket sooner or later — and the people buying those are exactly whom ONDC says it exists to protect. A flat fee is better than a percentage on large bills; it is still a share of a ₹300 order, and somebody has to bear it.

The trust stack is where this meets the individual. A 10,500-loan quarter for first-time borrowers is a good outcome; the same quarter brought credit cards with HDFC Bank as issuer and Bajaj Markets as distributor.[^2] A borrower who reaches a lender through an app, a distributor, a lending service provider and ONDC's rails needs to know, at the point of borrowing, who holds the data and who answers for the terms.

## Cross-layer connections

- **L1 — Identity:** GeM's seller verification and ONDC's participant trust stack both turn PAN, GST and Udyam status into the key that unlocks a market; the same goods in the same shop are purchasable by government or invisible to it depending on a registration state.[^1][^2]
- **L2 — Payments:** ONDC's credit and mutual-fund lines ride on the payments rail, and every fee ONDC sets is a cost the buyer eventually bears on a transfer. The ₹1.50 debate is a payments-policy question as much as a commerce one.[^2][^14]
- **L3 — Documents & Data Exchange:** the invoice, shipping bill and e-BRC behind an Exporter-on-Record order are where ONDC Exports will succeed or fail; the data-exchange layer is the real bottleneck in the export lane.[^2][^13]
- **L5 — Sectoral:** AgriStack's farmer identity is the credential that decides who can use ONDC's farmer and artisan services and the producer support described this week; the commerce layer inherits whatever exclusion the identity layer creates.[^2]
- **L6 — Governance & Grievance:** ONDC's complaint path runs from buyer app to network to consumer forum, while the procurement stack has no equivalent path at all: a bidder whose bid could not be uploaded has no published escalation route.[^3][^5]
- **L7 — Trust & Security:** the tender-stack outage, with no published cause as of December 9, sits awkwardly beside MeitY's guidance to government buyers to apply CERT-In's cyber-security controls matrix when procuring ICT — guidance not yet matched by an incident report on the procurement platform itself.[^4][^15]

## Watchlist

- **GeM complaint and payment series:** how many bid-health and collusion alerts led to action, and the median days from delivery acceptance to payment for MSE orders.
- **ONDC monthly volumes:** category-wise counts and complaints per 10,000 orders, restored as a regular series rather than a quarterly highlight.
- **ONDC's ₹1.50 seller-app fee:** a published implementation date and the network's own estimate of pass-through to a ₹300 kirana order.
- **NIC post-incident report:** cause, duration and affected tenders for the November 28–December outage, and a codified minimum extension under the System Malfunctioning Process.
- **TN e-procurement extensions:** whether the promised extensions give bidders the 15 days they asked for, and whether guarantee and DSC validity dates were adjusted alongside them.
- **ONDC Exports first transactions:** date, seller type and destination of the first export order, and the seller's settlement time under the Exporter-on-Record regime.

[^1]: https://ddnews.gov.in/en/gem-crosses-rs-18-4-lakh-crore-gmv-strengthens-indias-digital-public-procurement-ecosystem
[^2]: https://www.ondc.org/public/assets/newsletters/ondc-pulse-2026-27-q2.pdf
[^3]: https://www.ondc.org/pages/complaint.html
[^4]: https://www.moneycontrol.com/technology/nic-run-eprocure-etenders-portals-hit-by-outage-bidding-deadlines-extended-article-14095992.html
[^5]: https://www.dtnext.in/news/tamilnadu/tamil-nadus-e-tender-portal-back-after-10-day-outage-affected-bid-deadlines-extended
[^6]: https://www.dtnext.in/news/tamilnadu/tamil-nadus-e-tender-portal-down-for-a-week-rs-6000-crore-projects-caught
[^7]: https://indiashippingnews.com/business/gem-completes-a-decade-of-transforming-public-procurement-with-cumulative-gmv-exceeding-%E2%82%B920-lakh-crore
[^8]: https://www.medianama.com/2026/11/223-ondc-model-quick-commerce-firms
[^9]: https://www.clickpost.ai/blog/ondc-statistics
[^10]: https://www.tendersandbids.com/blog/cppp-nic-eprocurement-portals-down
[^11]: https://minaions.com/blog/government-e-procurement-cppp-portal-live-again
[^12]: https://www.instagram.com/p/DgthxMvHcfh
[^13]: https://raspinternational.in/blog/exporter-on-record-ecommerce-framework
[^14]: https://www.medianama.com/2026/12/223-aadhaar-digital-public-infrastructure-funding
[^15]: https://mkp.gem.gov.in/freezing-cryo-box/cryo-box/p-5116877-80421383673-cat.html
