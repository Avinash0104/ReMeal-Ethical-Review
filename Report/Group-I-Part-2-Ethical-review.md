<div align="center">

# ReMeal Ethical Review

### Part 2 Report: An Evidence-Based Ethical Review of ReMeal

**COMP3041 Professional Ethics** · Group I  
Module Convenor: Dr. Nabil El Ioini

| Name | Student ID |
| :--- | :---: |
| Tooba Nauman | 20712242 |
| Eunice Ying Yun Lee | 20613250 |
| Avinash Lakhwani | 20690297 |
| Song Tian Cheng | 20595032 |
| Yuze Jiang | 20593889 |

</div>

> **Note on evidence:** E-numbers (e.g. E18–E24) refer to screenshots listed in Appendix A and stored in [`evidence/screenshots/`](../evidence/screenshots/). Figures show selected screenshots side by side.

---

## Contents

- [1. Introduction](#1-introduction)
- [2. Stakeholders](#2-stakeholders)
- [3. Analysis of Ethical Issues Using the SE Code](#3-analysis-of-ethical-issues-using-the-se-code)
   - [3.1 Allergens and ingredient information](#31-allergens-and-ingredient-information)
   - [3.2 Refunds and cancellation](#32-refunds-and-cancellation)
   - [3.3 Food quality and vendor accountability](#33-food-quality-and-vendor-accountability)
   - [3.4 Data protection](#34-data-protection)
- [4. Application of Ethical Theories](#4-application-of-ethical-theories)
   - [4.1 The dilemma the SE Code cannot resolve](#41-the-dilemma-the-se-code-cannot-resolve)
   - [4.2 Utilitarian analysis](#42-utilitarian-analysis)
   - [4.3 Deontological analysis](#43-deontological-analysis)
   - [4.4 Comparing the conclusions](#44-comparing-the-conclusions)
- [5. Critical Reflection](#5-critical-reflection)
- [6. Recommendations for Improving Ethical Standing](#6-recommendations-for-improving-ethical-standing)
   - [Allergen disclosure and no silent substitution (R1, R2)](#allergen-disclosure-and-no-silent-substitution-r1-r2)
   - [A fair checkout and refund process (R3, R4)](#a-fair-checkout-and-refund-process-r3-r4)
   - [Vendor accountability (R5)](#vendor-accountability-r5)
   - [Data protection (R6, R7)](#data-protection-r6-r7)
- [7. References](#7-references)
- [8. Appendices](#8-appendices)
   - [Appendix A: Evidence log](#appendix-a-evidence-log)
   - [Appendix B: App review coding](#appendix-b-app-review-coding)
   - [Appendix C: Price check on takeaway cupcakes](#appendix-c-price-check-on-takeaway-cupcakes)
   - [Appendix D: Changes to ReMeal's documents since Part 1](#appendix-d-changes-to-remeals-documents-since-part-1)
   - [Appendix E: Mystery Bags category audit](#appendix-e-mystery-bags-category-audit)

**List of figures**

1. Mystery Bags list view (Section 3.1)
2. Substitution preselected at checkout (Section 3.1)
3. Consent and checkout information (Section 3.2)
4. Conflicting collection information (Section 3.2)
5. Food-quality information in listings (Section 3.3)
6. Privacy label and Account page (Section 3.4)
7. Privacy Policy collection and disclosure (Section 3.4)

---

## 1. Introduction

ReMeal is a Malaysian food-tech platform that enables food vendors to sell surplus food at discounted prices. Through its mobile app, consumers can purchase individual items or “Mystery Bags” with unspecified contents for collection, dine-in or delivery (ReMeal, n.d.-a). The platform benefits price-conscious consumers while helping vendors recover revenue and reduce food waste.

Its relevance to Malaysia is demonstrated by KPDN’s adoption of ReMeal under the MYSaveFood programme in 2025 (Bernama, 2025). However, balancing affordability, sustainability, food safety and commercial interests raises important ethical concerns.

Building on Part 1, this report examines four issues: allergen disclosure, refund fairness, vendor accountability and data protection. New evidence includes an app walkthrough, 38 Mystery Bag listings, six test checkouts, 34 app-store reviews, a price comparison and a review of ReMeal’s policies (Appendices A–E). These findings are evaluated using the ACM/IEEE Software Engineering Code of Ethics, utilitarianism and deontology, followed by critical reflection and recommendations.

---

## 2. Stakeholders

**Table 1.** *ReMeal’s stakeholders*

| Stakeholder | Type | Feature or practice that affects them | How it affects them | Evidence |
| :---- | :---- | :---- | :---- | :---- |
| Buyers with allergies or halal needs | Direct | No allergen or halal field; Mystery Bags; substitution on by default | Risk of an allergic reaction or of eating non-halal food; cannot give informed consent | E12–E13, E15, E18–E24, E26–E31; Terms §5.3; Koidis et al. (2024) |
| General buyers | Direct | Refund rules; conflicting pickup windows | Possible loss of food and money after a missed pickup; refund rules not shown at checkout | E03, E15, E16, E25; Terms §§5.7–5.8, 7.2.2; Obar and Oeldorf-Hirsch (2020) |
| Vendors (cafés, bakeries, hotels) | Direct (partners) | Per-sale fee; a Google Maps listing is the only joining requirement | Revenue from surplus, minus a fee on every sale; responsible for food quality | E12–E13, E21; ReMeal (n.d.-b, n.d.-c); Terms §9.3; Derqui and Filimonau (2024) |
| ReMeal Sdn Bhd | Direct (operator) | Fee on every sale; liability disclaimers | Income grows with sales, not waste prevented; risk shifted to vendors and buyers | E15, E16; ReMeal (n.d.-c); Terms §§9.2–9.3; Yang and Yu (2025) |
| ReMeal's developers | Direct | Decisions on listing fields, defaults and data handling | May be blamed for management decisions; professional standing at stake | E02, E06, E07; ReMeal (n.d.-e); Widder et al. (2023) |
| Delivery riders (Grab, pandago, Lalamove) | Direct (workers) | Delivery of time-sensitive surplus food | Delays risk food-safety failures outside their control | E13; EFSA (2018); Hishamuddin et al. (2024) |
| Full-price customers and competing shops | Indirect | Discounted bags replacing full-price sales | Lost full-price sales; retailer overproduction | E12, E19; Yang and Yu (2025) |
| Food banks and charities | Indirect | Surplus sold instead of donated | Less surplus may be donated | Lowrey et al. (2021) |
| Government (KPDN, MYSaveFood) | Indirect | Use of ReMeal's food-saved data | Public figures depend on the accuracy of ReMeal's data | E07; Bernama (2025); Zhang et al. (2023) |
| Environment and local community | Indirect | Possible overproduction or household waste | Waste shifted to homes; bags counted as saved but discarded | E19; Zhang et al. (2023); Yang and Yu (2025) |

Buyers with allergies or halal needs carry the most risk, because the app gives them no reliable way to know what they are eating. Mystery Bag listings consistently omit allergen and halal information (E18–E24; Figure 1), and even regular listings may not list ingredients (E12–E13). Checkout makes this worse by preselecting a replacement item when the chosen one is unavailable (E15, E26–E31; Figure 2), so even a careful buyer may receive something different.

General buyers benefit from cheaper meals, but they carry the financial risk when an order goes wrong. The refund rules are not shown before payment (E16), and users accept the Terms through a line of text rather than an active choice (E03; Figure 3). Conflicting pickup times at checkout (E15, E25; Figures 2 and 4) make missed collections more likely. Under §§5.7–5.8 of the Terms, cancellation and refunds depend on whether the vendor has accepted the order, and §7.2.2 excludes unreasonable pickup delays caused by the buyer, so a buyer misled by these times may have to dispute who was at fault to recover their money.

Vendors such as cafés, bakeries and hotels gain revenue from food they would otherwise throw away, but pay a fee on every sale. Joining requires only a Google Maps listing rather than a hygiene certificate (ReMeal, n.d.-b, n.d.-c), and the Terms leave responsibility for food quality with vendors (§§9.2–9.3). The listings we checked showed no hygiene rating or certification (E12–E13), and one described its box as “Last week’s veggies, today’s savings” (E21; Figure 5). Because vendors are not vetted, careful vendors share a marketplace with those who may clear lower-quality stock, while ReMeal earns a fee either way.

ReMeal Sdn Bhd, as the operator, earns on every transaction while its disclaimers shift risk onto vendors and buyers. Its checkout shows no refund policy or allergen warning before payment (E16) and preselects replacements for out-of-stock items (E15, E26–E31). Its income grows with the amount of food sold rather than the waste actually prevented, which is where its interests most clearly conflict with buyers’ safety.

ReMeal’s developers are direct stakeholders because many of the issues come from design decisions: precise location is on by default (E06), location and purchase history are linked to identity (E02), and no delete-account option was visible in the app (E07), although the Terms allow deletion by email request (§2.2). The Google Play data-safety label also declares that data is not encrypted in transit (ReMeal, n.d.-e). Developers may be blamed for failings decided by management, such as the refund rules, so their professional standing is at stake (Widder et al., 2023). Delivery riders from Grab, pandago and Lalamove carry time-sensitive surplus food (ReMeal, n.d.-a). EFSA (2018) identifies time and temperature as the main hazards for surplus food, so delays in hot weather could cause food-safety failures that riders cannot control (Hishamuddin et al., 2024).

Among indirect stakeholders, full-price customers and competing shops may lose out if discounted bags replace normal sales: Yang and Yu (2025) found that surprise bags can lead retailers to overproduce and draw away customers who would have paid full price, and listings advertise discounts of up to 50% (E12, E19). Food banks and charities may receive less surplus if vendors prefer to sell it (Lowrey et al., 2021), though we have no direct evidence of this in Malaysia. The government is affected because KPDN used ReMeal to record food saved under MYSaveFood (Bernama, 2025), so flaws in ReMeal’s data feed into public figures, and the app’s “CO2e saved” figure (E07) gives no explanation of how it is calculated. Finally, the environment and local community benefit only if the food is eaten. Zhang et al. (2023) found that people throw away surprise-bag food they dislike, yet the bag still counts as food saved, and some Mystery Bags give no indication of their contents at all (E19).

Overall, buyers, especially those with dietary restrictions, carry the most risk, while ReMeal and its vendors gain the most. The main impact lies in the safety and fair treatment of buyers.

---

## 3. Analysis of Ethical Issues Using the SE Code

This section evaluates ReMeal against the Software Engineering Code of Ethics and Professional Practice (ACM/IEEE-CS, 1999), using evidence collected on 14 and 16 November 2026 and documents checked on 4 December 2026 (Appendices A–E). Each issue follows a Claim, Evidence, Reasoning, Counterpoint structure. Table 2 summarises our verdict for each clause.

**Table 2.** *Clause verdicts at a glance*

| Issue | Clause | Verdict | Key evidence |
| :---- | :---- | :---- | :---- |
| Allergens | 1.03: Approve software only if they have a well-founded belief that it is safe, meets specifications, passes appropriate tests, and does not diminish quality of life, diminish privacy or harm the environment. The ultimate effect of the work should be to the public good. | Breaks | E12–E13, E18–E24, E26–E31 |
| Allergens | 1.04: Disclose to appropriate persons or authorities any actual or potential danger to the user, the public, or the environment, that they reasonably believe to be associated with software or related documents. | Partly meets | E09, E16; Terms §5.3 |
| Refunds | 1.06: Be fair and avoid deception in all statements, particularly public ones, concerning software or related documents, methods and tools. | Partly meets | E03, E16, E25 |
| Refunds | 1.02: Moderate the interests of the software engineer, the employer, the client and the users with the public good. | Breaks | E15, E16, E25; Terms §§5.7–5.8, 7.2.2 |
| Food quality | 6.07: Be accurate in stating the characteristics of software on which they work, avoiding not only false claims but also claims that might reasonably be supposed to be speculative, vacuous, deceptive, misleading, or doubtful. | Partly meets | E13, E16; Appendix C |
| Food quality | 3.14: Maintain the integrity of data, being sensitive to outdated or flawed occurrences. | Partly meets | E15, E25 |
| Data protection | 3.12: Work to develop software and related documents that respect the privacy of those who will be affected by that software. | Partly meets | E02, E05, E06, E08, E11 |
| Data protection | 3.13: Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized. | Breaks | E07, E08, E11 |
| Where ReMeal does well | 1.07: Consider issues of physical disabilities, allocation of resources, economic disadvantage and other factors that can diminish access to the benefits of software. | Meets | E03 (English/Malay toggle, guest mode) |
| Where ReMeal does well | 1.03 (as above), environmental aspect: the work should not harm the environment and should serve the public good. | Meets in intent, impact unverified | E07 (CO2e counter) |

### 3.1 Allergens and ingredient information

- **Claim:** ReMeal breaks clause 1.03 and only partly meets clause 1.04, because its ordering flow sells food without allergen information and gives users no practical way to find it before paying.

- **Evidence:** A census of every listing in the Mystery Bags category on 16 November 2026 (n = 38, 10 vendors) found that none displayed allergen or halal information, and 10 gave no indication of contents at all (Appendix E; E18–E24; Figure 1). At checkout, the out-of-stock setting defaulted to “Replace with alternative if available” in all six orders tested, and the only route for dietary needs was a free-text “Notes to Seller” box (E15, E26–E31; Figure 2).

- **Reasoning:** Which fields a listing contains, and what checkout defaults to, are engineering decisions. A system that sells food, sometimes unseen, without an allergen field cannot be “safe” for allergic users in the sense clause 1.03 requires. The default substitution makes this worse: even a buyer who checked a specific item may receive a different one. Clause 1.04 is only partly met, because the danger is disclosed in the Terms and Privacy Policy rather than at the point of purchase, where users actually decide. The Privacy Policy shows that ReMeal is aware that allergies matter (E09), which makes their absence from the interface harder to justify.

- **Counterpoint:** ReMeal could argue that vendors, not the platform, know the ingredients, and that the “Notes to Seller” box (E16) lets buyers raise allergies. For Mystery Bags, contents are unknown until packing. However, a free-text note gives no guarantee of a reply before pickup, and the BBC Panorama investigation into Just Eat showed that leaving allergen questions to restaurants produced wrong answers (Institute of Customer Service, 2019). A mandatory allergen field for vendors, or a “may contain common allergens” label on every Mystery Bag, would be feasible.

<table align="center"><tr><td align="center"><img src="../evidence/screenshots/E19_mystery-bags-list-2-gula_2026-11-16.png" width="260" alt="E19"><br><sub>E19</sub></td><td align="center"><img src="../evidence/screenshots/E18_mystery-bags-list-1-hogan_2026-11-16.png" width="260" alt="E18"><br><sub>E18</sub></td></tr></table>

<p align="center"><b>Figure 1.</b> <i>Mystery Bags list view, 16 November 2026. Left: Gula Cakery bags described only as “A little mystery, a lot of sweetness!” (E19). Right: Hogan Bakery bags give partial hints about contents. Neither shows allergen or halal information (E18).</i></p>

<table align="center"><tr><td align="center"><img src="../evidence/screenshots/E15_checkout-default-substitution_2026-11-14.png" width="260" alt="E15"><br><sub>E15</sub></td><td align="center"><img src="../evidence/screenshots/E26_checkout-mystery-bag-default-substitution_2026-11-16.png" width="260" alt="E26"><br><sub>E26</sub></td></tr></table>

<p align="center"><b>Figure 2.</b> <i>Out-of-stock setting preselected as “Replace with alternative if available (default)”. Left: Buffet in a Box checkout, also showing the store window 06:30–23:00 against item slots 13:30–14:30 (E15). Right: Pastries Mystery Bag checkout (E26).</i></p>

### 3.2 Refunds and cancellation

- **Claim:** ReMeal partly meets clause 1.06 and breaks clause 1.02. Its refund rules are published, but they are hidden from users at the moment of payment, and they leave buyers to bear the cost of failures the app itself can cause.

- **Evidence:** Users agree to the Terms through a line of text with no checkbox (E03; Figure 3). At checkout, no refund or cancellation policy and no link to the Terms is shown before payment (E16; Figure 3). Checkout also displays conflicting collection windows: the store’s 06:30–23:00 against the item’s 13:30–14:30 (E15; Figure 2). On another day, the same item’s checkout stated a window of 06:30–23:00 while also reporting “Sorry, no collection times available” (E25; Figure 4).

- **Reasoning:** Clause 1.06 is partly met because the rules are not false: they exist in the Terms. But consent by a line of text is weak when users spend only seconds on terms that take far longer to read (Obar and Oeldorf-Hirsch, 2020), and the conflicting windows are misleading in practice. A buyer who trusts “collect between 06:30 and 23:00” could arrive after 14:30 and find nothing. Because §7.2.2 excludes delays the buyer caused (Appendix D), the buyer must then argue that a delay created by the app’s own information was not their fault. Clause 1.02 is broken because the balance is one-sided: the app creates the confusion, while the buyer carries the burden of disputing it.

- **Counterpoint:** Surplus food is perishable and cannot be resold, so strict refund rules protect small vendors from losses. However, it justifies limits on refunds for buyers who simply change their minds, not for failures the app itself causes, such as contradictory pickup times. Showing the refund rules on the checkout screen would cost almost nothing.

<table align="center"><tr><td align="center"><img src="../evidence/screenshots/E03_signin-screen-consent-text_2026-11-14.png" width="260" alt="E03"><br><sub>E03</sub></td><td align="center"><img src="../evidence/screenshots/E16_checkout-no-refund-or-allergen-info_2026-11-14.png" width="260" alt="E16"><br><sub>E16</sub></td></tr></table>

<p align="center"><b>Figure 3.</b> <i>Consent and checkout. Left: consent by a line of text with no checkbox (E03). Right: checkout with “Add store to Favourites” pre-ticked and no refund policy, allergen warning or Terms link before payment (E16).</i></p>

<table align="center"><tr><td align="center"><img src="../evidence/screenshots/E12_listing-buffet-box-no-allergens_2026-11-14.png" width="260" alt="E12"><br><sub>E12</sub></td><td align="center"><img src="../evidence/screenshots/E25_checkout-buffet-no-collection-times_2026-11-16.png" width="260" alt="E25"><br><sub>E25</sub></td></tr></table>

<p align="center"><b>Figure 4.</b> <i>Conflicting collection information. Left: the listing restricts the item to Mon–Fri 13:30–14:30 (E12). Right: the checkout says “Collect your order between 06:30 and 23:00” and “Sorry, no collection times available” on the same screen (E25).</i></p>

### 3.3 Food quality and vendor accountability

- **Claim:** ReMeal partly meets clauses 6.07 and 3.14. Some listing information is accurate and useful, but the platform takes no responsibility for whether listings, prices and timings are correct.

- **Evidence:** The Buffet in a Box listing included vendor guidance to “consume within 2 hours and discard after 4 hours” (E13; Figure 5), but neither it nor any Mystery Bag listing we checked showed a hygiene rating or licence (E12–E13, E18–E24). One vendor described its box as “Last week’s veggies” (E21; Figure 5). The same item showed incompatible collection windows on two days (E15, E25; Figures 2 and 4). Our price check found that ReMeal’s crossed-out “original” prices were RM1–3 above the bakery’s own catalogue prices on all four boxes compared (Appendix C).

- **Reasoning:** The storage guidance shows that accurate, safety-relevant information can be displayed, which is why we rate clause 6.07 as partly met rather than broken. However, the price check shows that the app’s savings figures can overstate the real saving: offers advertised as 30% off were only 25.9–29.5% below the bakery’s own prices. This is the kind of “misleading” claim clause 6.07 warns against, although the differences are small. Clause 3.14 asks engineers to be “sensitive to outdated or flawed” data. Displaying two incompatible time windows on the same screen shows that the system does not validate vendor data before showing it to users. For surplus food near the end of its shelf life, inaccurate timing is a food-safety issue, as EFSA (2018) identifies time and temperature control as the main hazards.

- **Counterpoint:** ReMeal cannot inspect every vendor’s kitchen, and its vendors include established hotels with their own food-safety obligations. However, the platform decides what vendors must provide when they join, and a simple check that an item’s time window falls within the store’s collection hours is a basic validation step.

<table align="center"><tr><td align="center"><img src="../evidence/screenshots/E13_listing-buffet-box-full-description_2026-11-14.png" width="260" alt="E13"><br><sub>E13</sub></td><td align="center"><img src="../evidence/screenshots/E21_mystery-bags-list-4-dorsett-forus_2026-11-16.png" width="260" alt="E21"><br><sub>E21</sub></td></tr></table>

<p align="center"><b>Figure 5.</b> <i>Food-quality information. Left: storage guidance “consume within 2 hours and discard after 4 hours”, but no allergen, hygiene or licence information (E13). Right: a vegetable box described as “Last week’s veggies, today’s savings” (E21).</i></p>

### 3.4 Data protection

- **Claim:** ReMeal partly meets clause 3.12 and breaks clause 3.13. Its location handling is reasonable, but its Privacy Policy authorises collecting and sharing far more data than a food-ordering app needs.

- **Evidence:** The App Store label links precise location, purchase history and user and device IDs to the user’s identity (E02; Figure 6). The Privacy Policy permits collecting selfies, income and IMEI numbers (E08; Figure 7), and sharing data with credit bureaus, background-check providers and advertisers (E11; Figure 7). The app asks buyers to verify their phone number with a one-time code, although it offers a “Verify phone number later” option (E14). No delete-account option is visible on the Account page (E07; Figure 6); deletion is available only by email request (Terms §2.2). On the positive side, the app explains its location request and offers a manual map alternative (E05–E06).

- **Reasoning:** Clause 3.12 is partly met: the location prompt states its purpose, offers “Allow Once”, and the map option lets users avoid sharing GPS data. Clause 3.13, however, requires data to be used “only in ways properly authorized”. A buyer ordering discounted food has no reasonable expectation that their data might reach credit bureaus or background-check providers, and a privacy policy that permits this does not make it proportionate. Location combined with purchase history is highly identifying (de Montjoye et al., 2013), and because deletion requires an email request rather than an in-app control, withdrawing is harder than signing up.

- **Counterpoint:** Much of the collection is standard for payment processing and fraud prevention, and the broad wording may come from a generic template rather than actual practice. But the policy is what users agree to, so ReMeal is accountable for what it permits, whether or not it currently uses those permissions.

<table align="center"><tr><td align="center"><img src="../evidence/screenshots/E02_appstore-app-privacy-label_2026-11-14.png" width="260" alt="E02"><br><sub>E02</sub></td><td align="center"><img src="../evidence/screenshots/E07_account-page-no-delete-option_2026-11-14.png" width="260" alt="E07"><br><sub>E07</sub></td></tr></table>

<p align="center"><b>Figure 6.</b> <i>Left: App Store privacy label linking purchase history, precise location and identifiers to the user (E02). Right: Account page with a “CO2e saved” counter and no in-app deletion option; the tester’s name is blurred (E07).</i></p>

<table align="center"><tr><td align="center"><img src="../evidence/screenshots/E08_privacy-policy-s1-data-collected_2026-11-14.png" width="260" alt="E08"><br><sub>E08</sub></td><td align="center"><img src="../evidence/screenshots/E11_privacy-policy-s3-disclosure_2026-11-14.png" width="260" alt="E11"><br><sub>E11</sub></td></tr></table>

<p align="center"><b>Figure 7.</b> <i>Privacy Policy. Left: §1 permits collecting selfies, income, marital status and IMEI numbers (E08). Right: §3 permits disclosure to credit bureaus, background-check providers and advertisers (E11).</i></p>

---

## 4. Application of Ethical Theories

### 4.1 The dilemma the SE Code cannot resolve

The SE Code establishes professional duties but does not fully resolve conflicts between commercial interests, environmental benefits and individual safety. ReMeal’s Mystery Bags help reduce waste and recover revenue, but their unspecified contents prevent consumers from assessing dietary suitability. None of the 38 listings examined displayed allergen or halal information (E18–E24), creating tension with clauses 1.03 and 1.04 on safety and risk disclosure.

Although Terms §5.3 advises buyers with dietary restrictions to contact vendors, this guidance is absent from the purchase page. Clause 1.06 does not specify where such information must appear, while clause 1.02 requires competing interests to be balanced without defining acceptable levels of risk. Utilitarianism and deontology therefore provide additional perspectives for determining whether the Mystery Bag model is ethically justified.

### 4.2 Utilitarian analysis

Utilitarianism, the main form of consequentialism, judges an action by its consequences and favours the option that produces the greatest overall good. The benefits of Mystery Bags are clear: food is rescued, consumers pay less and vendors recover costs. A merchant on a similar platform in Singapore said that the model helps it pass savings on to customers (Chow and Tang, 2025).

However, bags sold do not necessarily equal food saved. Zhang et al. (2023) reported that consumers may throw away surprise-bag items they dislike, while Yang and Yu (2025) identified risks of overproduction and lost full-price sales. Kasko (2024) reported in Fox News a vegetarian buyer discarding every meat item in her bag, illustrating how waste can move from a vendor’s kitchen to a customer’s home. Missing allergen information also creates health risks, as product-related causes such as undeclared allergens are a recognised source of accidental allergic reactions (Michelsen-Huisman et al., 2018).

From a utilitarian perspective, Mystery Bags are justified only when their overall benefits outweigh these harms. Because an allergic reaction can be severe and irreversible, even a small probability carries a large expected cost. ReMeal should therefore measure food actually consumed rather than counting every bag sold as food saved (E07), and reduce the probability of harm through labelling.

### 4.3 Deontological analysis

Deontology judges an action by whether it fulfils moral duties rather than by its consequences. Because ReMeal takes payment as the vendor’s agent (Terms §1.1), it has a moral duty to provide sufficient information to protect consumers’ health and support informed decisions. Agreeing to receive unexpected food from a Mystery Bag does not mean customers have knowingly accepted undisclosed allergen risks. Allergens are normally stated clearly on food labels, so customers may naturally assume that the absence of a warning means the food is safe for them. Terms §5.3 states that the platform is not obliged to provide allergen information, but this cannot remove its responsibility to communicate potential risks clearly at the point of purchase, particularly for consumers with allergies or religious dietary requirements.

Kant’s principle of treating people as ends in themselves further challenges withholding safety information to preserve the surprise element or protect sales. Consumers should not be treated merely as a means for ReMeal and vendors to recover costs or meet waste-reduction targets. Our findings show that none of the 38 Mystery Bag listings displayed allergen or halal information (E18–E24), and that default substitutions at checkout (E15, E26–E31) may expose consumers to unexpected ingredients. ReMeal should therefore require vendors to disclose known allergen information, including for Mystery Bags, provide clear warnings and obtain consumers’ agreement before replacing unavailable items.

Kant’s universalisability test further questions this practice. If every food platform withheld known allergen information to maintain sales or the surprise element of Mystery Bags, consumers could no longer rely on platforms for essential safety information, undermining trust in food transactions. From a deontological perspective, environmental and commercial benefits cannot justify neglecting consumers’ fundamental rights to safety and informed consent. ReMeal may retain the Mystery Bag model only with minimum safeguards that fulfil these duties.

### 4.4 Comparing the conclusions

**Table 3.** *Utilitarian and deontological conclusions compared*

|   | Utilitarianism | Deontology |
| :---- | :---- | :---- |
| Verdict on Mystery Bags | Justified if the environmental and economic benefits outweigh the health risks and overproduction. | Permissible only if ReMeal fulfils its duties of disclosure and consent, even if sales or convenience fall. |
| What ReMeal must do | Measure food actually consumed rather than bags sold, and reduce the probability of harm, for example through allergen labelling. | Disclose known allergen and halal information before payment and obtain consent before any substitution. |
| Where they agree | Both accept that Mystery Bags have real value for vendors, buyers and the environment, and that the model can continue with safeguards. | *Shared view (see left)* |
| Where they disagree | Accepts some remaining risk if the overall benefit is high, so a general “may contain” label may be enough. | Agreeing to a surprise is not agreeing to undisclosed allergen or halal risk, so known information must be disclosed and substitutions approved by the buyer. |

The comparison shows that the two theories answer different questions. Utilitarianism asks whether the Mystery Bag model is worth keeping, and its answer depends on evidence that ReMeal does not yet collect: how much of the food sold is actually eaten. Deontology asks what ReMeal owes each buyer regardless of that total, and sets limits that no aggregate benefit can override. Neither theory requires ReMeal to abandon Mystery Bags. Together, they support keeping the model within clear ethical boundaries, which the recommendations in Section 6 set out.

---

## 5. Critical Reflection

In Part 1, we thought an allergen warning on each Mystery Bag would go a long way towards protecting buyers. At checkout, though, “Replace with alternative if available” was already selected (E26–E31). Suppose a buyer had asked the bakery about a particular bag and was satisfied with its answer. If the bag sold out, how much of that reassurance would carry over to the replacement? We had been too quick to assume that someone willing to let a baker choose the pastries was also willing to let the baker replace the order.

Clause 1.03 of the Software Engineering Code of Ethics asks engineers to have good grounds for believing that the software they approve is safe (ACM/IEEE-CS, 1999). Reading it alongside clause 1.02, which requires engineers to weigh competing interests against the public good, made us take the bakery’s position more seriously. A baker may only know what is left at closing time. Even so, the Code leaves us with a difficult question about who gets to decide how much uncertainty is acceptable.

The tension between the two theories became clearest when we imagined that the buyer could no longer be reached. On utilitarian grounds, a replacement might save a wasted trip and keep food from being thrown away, although even a small chance of a severe allergic reaction could outweigh those gains. Deontology drew our attention to whose permission mattered. Even if most buyers welcomed a replacement, their preferences could hardly authorise one on someone else’s behalf. We would therefore favour a refund when the buyer has given no express permission, accepting that the bakery might lose the sale.

That reasoning also made us reconsider our own recommendation to let buyers hide Mystery Bags. Why should anyone have to disclose an allergy to do so? Clause 3.12 on privacy helped us see how easily a safety feature could invite unnecessary disclosure. Buyers should simply be able to hide these listings without giving a reason.

We stopped before payment, so we cannot say whether vendors contact buyers before substituting an item. We came to see that an engineer could have grounds to raise a concern well before having proof of harm. Under clause 2.07, we would flag the preselected option to management, explain where our evidence ends, and ask how vendors handle unavailable orders. We would also test whether buyers understand the choice they are making before they pay.

---

## 6. Recommendations for Improving Ethical Standing

Table 4 sets out seven recommendations; the discussion below groups them by issue.

**Table 4.** *Recommendations*

| # | Recommendation | Issue addressed | Grounded in (theory and clause) | Trade-off or cost | Who acts |
| :---- | :---- | :---- | :---- | :---- | :---- |
| R1 | Make an allergen and halal field mandatory on every listing. Label every Mystery Bag “may contain common allergens”. Let any user hide Mystery Bags without having to declare an allergy. | Allergens | Deontology (informed consent); utilitarianism (harm reduction). Cl. 1.03, 1.04, 3.12 | Extra listing effort for vendors; a blanket label is less precise than a real list. | Developers and product team; vendors complete the field |
| R2 | Change the out-of-stock default from “Replace with alternative” to “Refund me”, and ask before any substitution. | Allergens, refunds | Deontology (consent to what is received). Cl. 1.03, 1.06 | More refunds and fewer completed sales. | Developers and management |
| R3 | Show the refund rules and a Terms link before payment. Replace consent by a line of text with an explicit tick-box. Untick “Add store to Favourites” by default. | Refunds | Deontology (consent, honesty). Cl. 1.06, 1.02 | A slightly longer checkout; some drop in conversions. | Developers and management |
| R4 | Refund automatically when an item is sold out or the shop is closed at pickup. Check that each item’s time window falls within store hours before showing it. | Refunds, food quality | Utilitarianism (loss falls on the party best placed to prevent it). Cl. 1.02, 3.14 | Vendors absorb more losses; validation logic must be built. | Management and developers; vendors |
| R5 | Require a current food premises licence (or equivalent) and a food-handler certificate at sign-up. Move storage guidance onto the main listing. Base the crossed-out price on the vendor’s own listed price. | Food quality | Utilitarianism (small cost per vendor against lower illness risk). Cl. 1.03, 6.07 | Slower sign-up; may put off very small sellers. | Management; vendors |
| R6 | Confirm that all traffic is encrypted in transit (TLS), and correct the Google Play data-safety label if it is inaccurate. | Data protection | Deontology (duty of care). Cl. 3.12, 6.07 | Low engineering cost; certificate upkeep. | Developers |
| R7 | Cut the Privacy Policy back to what ordering needs: remove selfies, income, marital status, IMEI and sharing with credit bureaus, background-check providers and advertisers. Get explicit consent before using allergy information. Add in-app account deletion. | Data protection | Deontology (people not used merely as a means); utilitarianism (small benefit of the data against breach harm). Cl. 3.12, 3.13 | Loses some advertising income and fraud-check capability. | Management, legal team and developers |

### Allergen disclosure and no silent substitution (R1, R2)

Missing allergen information and default substitutions undermine informed consent (E18–E24, E26–E31). Mandatory allergen disclosure and explicit substitution approval would fulfil deontological duties while reducing potential harm. Too Good To Go already requires vendors to provide allergen information on request (Too Good To Go, 2025, cl. 4.4), demonstrating the feasibility of disclosure requirements. Allowing users to hide Mystery Bags without declaring an allergy also protects their privacy.

### A fair checkout and refund process (R3, R4)

Displaying refund conditions before payment and requiring explicit acceptance would improve transparency and informed consent. Too Good To Go’s cancellation policy demonstrates that greater flexibility is possible within a surplus-food business model (Too Good To Go, 2025, cl. 3.8). Automatic refunds for vendor failures and validation of collection times would ensure that financial losses fall on those best positioned to prevent them, supporting utilitarian fairness.

### Vendor accountability (R5)

Requiring a food premises licence and a food-handler certificate at sign-up costs each vendor little and lowers the risk of illness for many buyers, which is a favourable utilitarian trade. Moving storage guidance such as “consume within 2 hours” (E13) onto the main listing puts safety information where buyers decide. Basing the crossed-out price on the vendor’s own listed price would also make the app’s savings figures accurate, addressing the RM1–3 overstatement found in Appendix C and clause 6.07’s warning against misleading claims.

### Data protection (R6, R7)

The Google Play label declares that ReMeal’s data is not encrypted in transit (ReMeal, n.d.-e). We could not verify this by testing network traffic, so R6 asks ReMeal to confirm that all traffic uses TLS and to correct the label if it is wrong, which costs little either way. R7 reduces collection to what ordering needs. A buyer of discounted food should not have their data shared with credit bureaus or advertisers (E11), and treating customers as a source of data conflicts with Kant’s principle that people must not be used merely as a means. Explicit consent before using allergy information (E09), and an in-app deletion control in place of the current email request (E07; Terms §2.2), would bring practice closer to clauses 3.12 and 3.13.

---

## 7. References

ACM/IEEE-CS (1999) *Software Engineering Code of Ethics and Professional Practice*, version 5.2. Available at: <https://www.computer.org/education/code-of-ethics> (Accessed: 4 December 2026).

Bernama (2025) ‘Domestic Trade Ministry teams up with ReMeal to reduce food waste at Ramadan bazaars’, *Malay Mail*, 15 March. Available at: <https://www.malaymail.com/news/malaysia/2025/03/15/domestic-trade-ministry-teams-up-with-remeal-to-reduce-food-waste-at-ramadan-bazaars/169678> (Accessed: 4 December 2026).

Chow, E. and Tang, L. (2025) ‘Mystery food boxes gaining popularity in Singapore, as merchants aim to cut food waste’, *CNA*, 12 August, updated 13 August. Available at: <https://www.channelnewsasia.com/singapore/food-mystery-boxes-surprise-bags-gain-popularity-tackle-waste-5290316> (Accessed: 4 December 2026).

de Montjoye, Y.-A., Hidalgo, C.A., Verleysen, M. and Blondel, V.D. (2013) ‘Unique in the crowd: The privacy bounds of human mobility’, *Scientific Reports*, 3, article 1376. <https://doi.org/10.1038/srep01376>

Derqui, B. and Filimonau, V. (2024) ‘The (de)motives for using food waste reduction apps among hospitality providers’, *Sustainable Development*, 32(6), pp. 7262–7277. <https://doi.org/10.1002/sd.3070>

EFSA Panel on Biological Hazards (BIOHAZ) (2018) ‘Hazard analysis approaches for certain small retail establishments and food donations: Second scientific opinion’, *EFSA Journal*, 16(11), article 5432. <https://doi.org/10.2903/j.efsa.2018.5432>

Hishamuddin, N.S., Mustafa, E. and Sadiman, M.Q. (2024) ‘Examining food safety practices of food delivery riders using the KAP theory’, *Journal of Tourism, Hospitality & Culinary Arts*, 16(1), pp. 968–980.

Institute of Customer Service (2019) ‘Just Eat in the firing line over allergens and hygiene’, 17 January. Available at: <https://www.instituteofcustomerservice.com/just-eat-in-the-firing-line-over-allergens-and-hygiene/> (Accessed: 4 December 2026).

Kasko, B. (2024) ‘Mystery food bags bought at Whole Foods on deep discount go TikTok viral: “Hit or miss”’, *Fox News*, 2 October. Available at: <https://www.foxnews.com/food-drink/food-bags-bought-whole-foods-discount-go-tiktok-viral-hit-miss> (Accessed: 4 December 2026).

Koidis, T., Jia, W., Stoikidou, T., Walker, M. and Gowland, M.H. (2024) *Food allergy awareness champions: Improving food safety standards in online food procurement for people with food hypersensitivities*. Food Standards Agency. <https://doi.org/10.46756/sci.fsa.zzx336> (Accessed: 7 December 2026).

Lowrey, J.D., Richards, T.J. and Hamilton, S.F. (2021) ‘Food banks and retail markups’, *European Review of Agricultural Economics*, advance article. <https://doi.org/10.1093/erae/jbab047>

Michelsen-Huisman, A.D., van Os-Medendorp, H., Blom, W.M., Versluis, A., Castenmiller, J.J.M., Noteborn, H.P.J.M., Kruizinga, A.G., Houben, G.F. and Knulst, A.C. (2018) ‘Accidental allergic reactions in food allergy: Causes related to products and patient’s management’, *Allergy*, 73(12), pp. 2377–2381. <https://doi.org/10.1111/all.13560>

Miss Shortcakes (n.d.) *Cupcakes* [online catalogue]. Available at: <https://miss-shortcakes.com/collections/cupcakes> (Accessed: 4 December 2026).

Obar, J.A. and Oeldorf-Hirsch, A. (2020) ‘The biggest lie on the Internet: Ignoring the privacy policies and terms of service policies of social networking services’, *Information, Communication & Society*, 23(1), pp. 128–147. <https://doi.org/10.1080/1369118X.2018.1486870>

ReMeal (2024a) *Terms & Conditions*. Last updated 21 May 2024. Available at: <https://remeal.app/terms-and-conditions> (Accessed: 4 December 2026).

ReMeal (2024b) *Privacy Policy*. Last updated 9 June 2024. Available at: <https://remeal.app/privacy-policy> (Accessed: 4 December 2026).

ReMeal (n.d.-a) *ReMeal: Don’t Waste It. ReMeal It.* Available at: <https://remeal.app/> (Accessed: 4 December 2026).

ReMeal (n.d.-b) *Joining as a Seller*. Available at: <https://remeal.app/guides/joining-as-a-seller> (Accessed: 4 December 2026).

ReMeal (n.d.-c) *List Your Products for Free* [pricing and seller information]. Available at: <https://remeal.app/pricing> (Accessed: 4 December 2026).

ReMeal (n.d.-d) *Refunds and Payouts*. Available at: <https://remeal.app/guides/refunds-and-payouts> (Accessed: 4 December 2026).

ReMeal (n.d.-e) *ReMeal – Rescue Surplus Food* [Google Play listing]. Available at: <https://play.google.com/store/apps/details?id=app.remeal.user&hl=en&gl=MY> (Accessed: 4 December 2026).

ReMeal (n.d.-f) *ReMeal – Rescue Surplus Food* [Malaysian App Store listing and written reviews]. Available at: <https://apps.apple.com/my/app/remeal-rescue-surplus-food/id6499340832> (Accessed: 4 December 2026).

ReMeal (n.d.-g) *Miss Shortcakes, M City, Jalan Ampang* [store page]. Available at: <https://remeal.app/shop/stores/miss-shortcakes> (Accessed: 4 December 2026).

Too Good To Go (2025) *Terms & Conditions for Marketplace: Store Terms*, version 3.0, effective 7 July 2025. Available at: <https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-marketplace> (Accessed: 4 December 2026).

Widder, D.G., Zhen, D., Dabbish, L. and Herbsleb, J. (2023) ‘It’s about power: What ethical concerns do software engineers have, and what do they (feel they can) do about them?’, in *Proceedings of the 2023 ACM Conference on Fairness, Accountability, and Transparency (FAccT ’23)*. <https://doi.org/10.1145/3593013.3594012>

Yang, L. and Yu, M. (2025) ‘Too Good To Go: Combating food waste with surprise clearance’, *Management Science*, 72(3), pp. 2307–2325. <https://doi.org/10.1287/mnsc.2023.03001>

Zhang, Y., van Herpen, H.W.I. and van Loo, E.J. (2023) ‘How do consumers handle food in surprise bags at home? The influence of product liking’ [conference abstract], in *Book of Abstracts of the Joint SCORAI-ERSCP-WUR Conference: Transforming Consumption-Production Systems Toward Just and Sustainable Futures (SCP23)*. Wageningen: Wageningen University & Research, p. 84. Available at: <https://research.wur.nl/en/publications/how-do-consumers-handle-food-in-surprise-bags-at-home-the-influen/> (Accessed: 4 December 2026). 

---

## 8. Appendices

### Appendix A: Evidence log

E01–E16 were captured on 14 November 2026 and E18–E31 on 16 November 2026, on an iPhone running ReMeal version 1.1.19 (iOS). E17 was reserved for a Google Play data-safety screenshot that was not captured; Appendix D records the web check used instead. Personal details were blurred before the screenshots were stored in the group repository.

| ID | Date | What it shows | Used in |
| :---- | :---- | :---- | :---- |
| E01 | 14 Nov | App Store version history: all release notes since 1.1.9 read only “Bug fixes and performance improvements” | Version tested |
| E02 | 14 Nov | App Store privacy label: precise and coarse location, purchase history, user and device IDs linked to identity | 2, 3.4, Table 2 |
| E03 | 14 Nov | Sign-in screen: consent given by a line of text (“By creating an account, you agree…”), no checkbox; guest option; English/Malay toggle | 2, 3.2, Table 2, 6 |
| E04 | 14 Nov | iOS prompt: Google sign-in “allows the app and website to share information about you” | Not cited in text |
| E05 | 14 Nov | Set Location screen: “Use Current Location” or “Set From Map” | 3.4, Table 2 |
| E06 | 14 Nov | Location permission with stated purpose; precise location on by default | 2, 3.4, Table 2 |
| E07 | 14 Nov | Account page: “CO2e saved” counter; no in-app deletion control or privacy settings visible (deletion by email request, Terms §2.2) | 2, 3.4, Table 2, 4.2, 6, App. D |
| E08 | 14 Nov | Privacy Policy §1A–B: selfies, income, marital status, IMEI, advertising IDs | 3.4, Table 2 |
| E09 | 14 Nov | Privacy Policy §1C–F: allergy information shared with support processed on “legitimate interests” | 3.1, Table 2, 6 |
| E10 | 14 Nov | Privacy Policy §2A: due diligence, risk assessment, data linked across vendor and consumer roles | Not cited in text |
| E11 | 14 Nov | Privacy Policy §3: sharing with credit bureaus, background-check providers, advertisers | 3.4, Table 2, 6 |
| E12 | 14 Nov | Listing (Buffet in a Box): RM18 (was RM36), “5 left”, time window; no ingredient, allergen or halal information | 2, 3.2, 3.3, Table 2, 4.1 |
| E13 | 14 Nov | Same listing, full description: “consume within 2 hours and discard after 4 hours”; still no allergen information | 2, 3.3, Table 2, 4.1, 6 |
| E14 | 14 Nov | Phone number verification by one-time code (WhatsApp/SMS), with a “Verify phone number later” option | 3.4 |
| E15 | 14 Nov | Checkout: out-of-stock default “Replace with alternative”; conflicting pickup windows (06:30–23:00 vs 13:30–14:30); delivery disabled | 2, 3.1, 3.2, 3.3, Table 2, 4.1, 4.3, 6, App. E |
| E16 | 14 Nov | Checkout: no refund policy, allergen warning or Terms link before payment; “Add store to Favourites” pre-ticked | 2, 3.1, 3.2, Table 2, 6 |
| E17 | — | Not captured: reserved for a Google Play data-safety screenshot (see Appendix D) | App. D |
| E18–E24 | 16 Nov | Mystery Bags category list, 38 listings: no allergen or halal information; Gula Cakery bags show no contents; E21 includes “Last week’s veggies” | 2, 3.1, 3.3, Table 2, 4.1, 4.3, 6, App. E |
| E25 | 16 Nov | Buffet in a Box checkout: “06:30–23:00” and “Sorry, no collection times available” on one screen | 2, 3.2, 3.3, Table 2, 6, App. E |
| E26–E27 | 16 Nov | Mystery Bag checkout: substitution on by default; “Add store to Favourites” pre-ticked | 2, 3.1, Table 2, 4.3, 5, 6 |
| E28–E31 | 16 Nov | Four more checkouts with the same defaults | 2, 3.1, Table 2, 4.3, 5, 6 |

### Appendix B: App review coding

On 4 December 2026, the Malaysian Google Play listing returned 22 written reviews dated 29 May 2024 to 19 September 2026. Apple’s Malaysian review feed returned 12, dated 18 February 2025 to 1 September 2026 (ReMeal, n.d.-e, n.d.-f). Both searches used the consumer app and newest-first ordering. All 34 comments returned were included, including brief comments and those in Malay. Star ratings without text were excluded. Storefronts can return different selections, so these figures describe the comments retrieved, not all ReMeal users.

The table gives a provisional classification. Each comment counts once, under its main concern or reason for praise. When a comment covered several topics, the title or the problem the reviewer wanted fixed guided the choice. A complaint that a meal was expensive counted under value for money unless the reviewer also questioned the advertised comparison price. G and A identify anonymised Google Play and App Store records, respectively.

Limited choice or delivery was the main concern in 13 comments. One reviewer questioned the comparison prices, a concern examined in Appendix C. No comment focused mainly on food safety, although one mentioned shelf life. The support example describes a successful intervention at pickup and says nothing about refund outcomes.

Two independent coders have not yet checked these classifications. The proposed check uses the same 20 comments for both coders, 13 from Google Play and seven from Apple. Each coder assigns one theme without seeing the other’s answers or the provisional codes. Agreement is the number of matching pairs divided by 20, recorded before discussing disagreements. No agreement score is claimed.

**Table B1.** *Main theme of each written review*

| Theme | Google Play | App Store | Example (paraphrased, anonymised) |
| :---- | :---- | :---- | :---- |
| Price honesty | 1 | 0 | G01 questioned whether prices rose before a discount. |
| Food quality or safety | 0 | 0 | A07 mentioned shelf life but focused on price. |
| Refunds and support | 0 | 1 | A01 described support finding another entrance for pickup. |
| App bugs | 2 | 0 | G10 reported that the app rejected a matching address and location. |
| Vendor or delivery availability | 12 | 1 | G05 could find only one seller nearby. |
| Value for money | 4 | 6 | A03 welcomed a buffet deal. G14 felt the trip outweighed the saving. |
| Waste reduction | 0 | 3 | A06 questioned how ordinary food offers prevented waste. |
| Ease of use | 1 | 1 | G08 found pickup coordination confusing. A05 found ordering easy. |
| General praise | 2 | 0 | G18 praised the app without giving a reason. |
| **Total** | **22** | **12** | **34 written reviews** |

### Appendix C: Price check on takeaway cupcakes

On 4 December 2026, we compared four boxes listed for collection at Miss Shortcakes on Jalan Ampang (ReMeal, n.d.-g) with the bakery’s online catalogue (Miss Shortcakes, n.d.). We matched the number of cupcakes and the range, regular or premium. We excluded buffet tickets and Mystery Bags, as we wanted to compare a known quantity of food. All prices are in RM. “Difference” shows how much ReMeal’s crossed-out price exceeded the bakery’s price.

All four offers were below the bakery’s listed prices, but the real saving was smaller than the advertised 30%, ranging from 25.9% to 29.5%. For four premium cupcakes, the RM37.80 offer was 30% below ReMeal’s RM54.00 reference price but only 25.9% below the bakery’s RM51.00.

**Table C1.** *Advertised and real savings*

| Cupcakes per box | ReMeal original | ReMeal offer | Bakery price | Difference | Real saving vs bakery |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 4 regular | 45.00 | 31.50 | 43.00 | +2.00 | 26.7% |
| 12 regular | 133.00 | 93.10 | 132.00 | +1.00 | 29.5% |
| 4 premium | 54.00 | 37.80 | 51.00 | +3.00 | 25.9% |
| 6 premium | 80.00 | 56.00 | 77.00 | +3.00 | 27.3% |

### Appendix D: Changes to ReMeal's documents since Part 1

We compared the points recorded in Part 1 with the public documents available on 4 December 2026. The Terms and Privacy Policy still carried the revision dates recorded on 27 October. Without complete dated copies of both versions, we could compare the provisions we had cited but could not rule out edits elsewhere.

**Terms and Conditions (ReMeal, 2024a).** The page still gives 21 May 2024 as its revision date. Section 5.3 directs buyers with dietary restrictions to the vendor, and §§5.7–5.8 tie the right to cancel and obtain a refund to whether the vendor has accepted the order. On rereading §7.2.2, we found that the exclusion for unreasonable pickup delays applies when the buyer caused the delay. Section 6.10 also addresses payment disputes, and the seller guide describes refunds after completion (ReMeal, n.d.-d). Our Part 1 account overstated how widely the exclusion applied, and this report uses the narrower reading.

**Privacy Policy (ReMeal, 2024b).** The policy still gives 9 June 2024 as its revision date. Sections 1 and 3 describe possible collection and disclosure, including allergy information volunteered to customer care. Section 7 describes protective measures without specifying how each transmission is secured. A separate provision in the Terms (§2.2) explains that users can request account deletion by email, even though no deletion control appeared in E07.

**Google Play data safety (ReMeal, n.d.-e).** The Malaysian listing showed an app update on 1 December 2026. Its developer declaration still read “Data isn’t encrypted” and said users could request deletion. The app-update date does not date a change to the declaration. This web check neither verifies network traffic nor supplies the missing Android screenshot E17, so this report treats the encryption issue as declared rather than tested.

We found no confirmed change to the provisions compared. The refund and deletion details change our interpretation of the earlier evidence, but we cannot date them as new policies.

### Appendix E: Mystery Bags category audit

On 16 November 2026, between 14:22 and 14:23, the tester recorded 38 identifiable entries in the Mystery Bags list (E18–E24). One partly visible entry was excluded because its outlet and price were cut off. The sample covers 10 brands and 22 outlet labels. Only 13 entries were available to order. We retained the 22 sold-out entries and three from closed outlets because buyers could still see their descriptions.

None of the 38 entries showed explicit allergen information or halal status in the list view. Ten gave examples of possible contents, 18 named a type or quantity of food and 10 gave no indication of what was inside. All 10 in that last group belonged to Gula Cakery, so the same wording across outlets accounts for much of the pattern. With 22 descriptions truncated, we cannot extend these findings to every product detail page or infer the food’s halal status.

The six checkout examples cover five products from the Mystery Bags category and Buffet in a Box. E15 and E25 show the same product on different days, and we counted it once. All six had replacement preselected, but the walkthrough ended before payment.

**Table E1.** *Mystery Bags census summary*

| Measure | Count | Share of 38 entries |
| :---- | :---- | :---- |
| Entries recorded | 38 | 100% |
| Showing allergen or halal information | 0 | 0% |
| Giving examples of possible contents | 10 | 26% |
| Naming only a type or quantity of food | 18 | 47% |
| Giving no indication of contents | 10 | 26% |
| Available / sold out / outlet closed | 13 / 22 / 3 | 34% / 58% / 8% |
