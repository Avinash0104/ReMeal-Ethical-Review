# **ReMeal Ethical Review – Part 2 Report** 

COMP3041 Professional Ethics · Group I · Report due 10 Dec 2026 · 3,000–4,000 words

## **Title page**

**An Evidence-Based Ethical Review of ReMeal: Part 2 Report**

COMP3041 Professional Ethics · Group I · Module Convenor: Dr. Nabil El Ioini

| Name | Student ID |
| ----- | ----- |
| Tooba Nauman | 20712242 |
| Eunice Ying Yun Lee | 20613250 |
| Avinash Lakhwani | 20690297 |
| Tian Cheng Song | 20595032 |
| Yuze Jiang | 20593889 |

Word count (excluding title page, tables, figures, references and appendices)

| Section | Owner | Target words | Commit history  | Status |
| ----- | ----- | ----- | ----- | ----- |
| 1\. Introduction | \[tooba\] | 300 |  | started |
| 2\. Stakeholders | \[avinash\] | 600 |  | Not started |
| 3\. SE Code analysis | \[avinash, name\] | 1,100 |  | Not started |
| 4\. Ethical theories | \[name\] | 800 |  | Not started |
| 5\. Critical reflection | \[Jiang Yuze\] | 400 |  | Not started |
| 6\. Recommendations | \[name\] | 400 |  | Not started |
| References and appendices | \[Jiang Yuze, Tooba\] | not counted |  | Not started |
| Final edit (one voice, word count) | \[name\] | not counted |  | Not started |

**Internal deadlines:**  

## **1\. Introduction**
ReMeal is a Malaysian food-tech platform, operated by ReMeal Sdn Bhd in Kuala Lumpur, that allows cafés, bakeries, hotels and supermarkets to sell their unsold surplus food at a discount. Through its mobile app, available on Google Play and the Apple App Store, consumers can buy individual items or “Mystery Bags” of unspecified contents, then collect them in store, dine in, or arrange delivery through partners such as Grab, pandago and Lalamove (ReMeal, n.d.). The platform serves two groups: price-conscious consumers looking for cheaper meals and food vendors seeking to recover revenue from food that would otherwise be thrown away.
ReMeal is significant because it applies a business model popularised internationally by apps such as Too Good To Go to the Malaysian market, where food waste is a recognised national concern. Its relevance extends beyond its users: in 2025, the Ministry of Domestic Trade and Cost of Living used ReMeal to record food saved at Ramadan bazaars under its MYSaveFood programme (Bernama, 2025). Because a surplus-food platform must balance affordability, sustainability, food safety and commercial interests, it raises ethical questions that go beyond whether the software works.
In Part 1, we identified four ethical issues through a hands-on investigation of the app and its Terms and Conditions, Privacy Policy and data-safety declaration: missing allergen information, a one-sided refund policy, limited accountability for food quality, and personal data that is not encrypted in transit. This report develops that review with new evidence, including a coded analysis of app store reviews, a price comparison, a privacy and tracker audit, and a re-examination of ReMeal’s published policies.
The report first identifies the stakeholders affected by the platform, then evaluates each issue against the ACM/IEEE Software Engineering Code of Ethics. It then applies utilitarianism and deontology to a dilemma the Code cannot resolve, reflects critically on the two approaches, and concludes with recommendations for improving ReMeal’s ethical standing.


## **2\. Stakeholders**

*Target: about 600 words, plus the table (which isn't counted). The brief asks for direct users, the operating company, its developers, business partners or workers, and indirect stakeholders who never use the app but are affected by it. For each: which feature or practice affects them, how, and what evidence shows it.*

*The top band wants indirect stakeholders included and every effect backed by evidence. Fill the table first, then write a short paragraph on the stakeholders most affected.*

ReMeal's stakeholders fall into two groups: those who use or run the platform directly, and those who never open the app but are still affected by it. Buyers with allergies or halal needs carry the most risk, because the app gives them no reliable way to know what they are eating. Mystery Bag listings consistently omit allergen and halal information (E18–E24), and even regular listings may not list ingredients (E12–E13). This risk is made worse by checkout, which automatically substitutes an alternative item when the chosen one is unavailable (E15, E26–E31), so even a buyer who selects carefully may receive something different. General buyers benefit from cheaper meals, but they carry the financial risk when an order goes wrong. The refund rules are never shown before payment (E16), and users accept the Terms without actively agreeing to them (E03). Conflicting pickup times at checkout (E15, E25) make missed collections more likely, and under s5.8 and s7.2 of the Terms, a buyer who misses pickup loses both the food and the money.
Vendors such as cafés, bakeries and hotels gain revenue from food they would otherwise throw away, but pay a fee on every sale, and joining requires only a Google Maps listing rather than a hygiene certificate (ReMeal, n.d.). This makes signing up easy, but honest vendors share a marketplace with unvetted ones, and the Terms leave responsibility for food quality with vendors (§9.2–9.3). ReMeal Sdn Bhd, as the operator, earns on every transaction while its disclaimers shift risk onto vendors and buyers. Its income grows with the amount of food sold, not the waste actually prevented, which is where its interests most clearly conflict with buyers' safety.
ReMeal's developers are direct stakeholders because many of the issues come from their design decisions: precise location is on by default (E06), location and purchase history are linked to identity (E02), there is no delete-account option (E07), and the Play Store data-safety label states that data is not encrypted in transit. Developers may also be blamed for failings decided by management, such as the refund rules, so their professional standing is at stake. Delivery riders from Grab, pandago and Lalamove carry time-sensitive surplus food (ReMeal, n.d.). Since EFSA (2018) identifies time and temperature as the main hazards for surplus food, delays could make riders part of a food safety failure they cannot control, although we have not yet gathered direct evidence of their experience.
Among indirect stakeholders, full-price customers and competing shops may lose out if discounted bags replace normal sales, as Yang and Yu (2025) found that surprise bags can lead retailers to overproduce and draw away customers who would have paid full price. Food banks and charities may receive less surplus if vendors prefer to sell it, though we have no direct evidence of this in Malaysia yet. The government is affected because the Ministry of Domestic Trade and Cost of Living used ReMeal to record food saved under MYSaveFood (Bernama, 2025), so any flaws in ReMeal's data feed into public figures. Finally, the environment and local community benefit only if the food is actually eaten. Zhang et al. (n.d.) found that people throw away surprise-bag food they dislike, yet the bag still counts as food saved.
Overall, buyers, especially those with allergies, carry the most risk, while ReMeal and vendors gain the most, and the main conflict lies between ReMeal's per-sale revenue and buyers' safety and fair treatment.


## **3\. Analysis of Ethical Issues Using the SE Code**

*Target: about 1,100 words, roughly 250 per issue. The SE Code is the primary guide here. Cite clauses by number and show where ReMeal **meets, partly meets or breaks** each one. Include at least one place where ReMeal does well; a one-sided analysis scores lower. Check every clause against the [official Code](https://ethics.acm.org/code-of-ethics/software-engineering-code/).*

### **Clause verdicts at a glance**

| Issue | Clause | Verdict (meets / partly meets / breaks) | Key evidence |
| ----- | ----- | ----- | ----- |
| Allergens | 1.03 |  |  |
| Allergens | 1.04 |  |  |
| Refunds | 1.06 |  |  |
| Refunds | 1.02 |  |  |
| Food quality | 6.07 |  |  |
| Food quality | 3.14 |  |  |
| Data protection | 3.12 |  |  |
| Data protection | 1.03 |  |  |
| \[Something ReMeal does well, e.g. waste reduction, 1.02 or 1.07\] |  |  |  |

### **3.1 Allergens and ingredient information**

* **Claim:** \[Which clause, and the verdict.\]  
* **Evidence:** \[Your screenshot (E\#), Terms §5.3, and new Part 2 evidence such as review counts or the Mystery Bag purchase.\]  
* **Reasoning:** \[Why this evidence meets, partly meets or breaks the clause.\]  
* **Counterpoint:** \[ReMeal's best defence, e.g. the Terms tell users to contact vendors. Then explain why it only partly works.\]

### **3.2 Refunds and cancellation**

* **Claim:**  
* **Evidence:**  
* **Reasoning:**  
* **Counterpoint:**

### **3.3 Food quality and vendor accountability**

* **Claim:**  
* **Evidence:**  
* **Reasoning:**  
* **Counterpoint:**

### **3.4 Data protection**

* **Claim:**  
* **Evidence:** \[Play data-safety label, Exodus Privacy report, Privacy Policy §7, re-check for changes since Part 1.\]  
* **Reasoning:**  
* **Counterpoint:**

## **4\. Application of Ethical Theories**

*Target: about 800 words. The brief is specific here: first explain precisely why the SE Code cannot resolve the dilemma, then apply **at least two theories to the same dilemma** and compare their conclusions. Don't describe the theories in general terms; apply each one to our own evidence.*

### **4.1 The dilemma the SE Code cannot resolve**

The SE code provides professional principles for SE engineers, but it does not offer solutions to every ethical dilemma faced by ReMeal. The Mystery Bag model is the dilemma that cannot be solved by SE code. The element of surprise box encourages customers to purchase surplus food that might be otherwise discarded, which serves the employer and the waste goal. However, this model makes the allergen and specific food information disclosure impossible. Among 38 Mystery Bag listings we examined, none of them showed allergen or halal information (E18-E24). This places Clause 1.03 and Clause 1.04 in tension with the objective of making surplus food accessible and reducing waste. Although Clause 1.02 requires engineers to balance competing interests, it does not specify how to balance environmental and economic benefits against the potential health risks faced by consumers with food allergies. The Mystery bag model is also a business decision made by ReMeal’s management outside the engineer’s control, limiting the engineer’s authority to change the underlying business model.

### **4.2 Utilitarian analysis**

*Weigh the outcomes using our evidence: food rescued and money saved against allergic-reaction risk, food discarded at home (Zhang et al.; Yang and Yu, 2025), and what the coded reviews show.*
A major branch of Consequentialism. The morality of an action is determined solely by its outcomes or consequences; max net utility
\[Write here\]

### **4.3 Deontological analysis**

*Apply duty and informed consent to the same dilemma: can a buyer consent to a bag they can't see? Apply the universalisability test to ReMeal's rule.*
The morality of an action is based on whether it follows a set of rules or duties
\[Write here\]

### **4.4 Comparing the conclusions**

|  | Utilitarianism | Deontology |
| ----- | ----- | ----- |
| Verdict on Mystery Bags |  |  |
| What ReMeal must do |  |  |
| Where they agree |  |  |
| Where they disagree |  |  |

\[Write here: what the comparison reveals that neither theory shows alone. This is what the top grade band calls "adds insight".\]

*Optional: a short virtue-ethics view (what would a responsible food platform do?) if the word count allows.*

## **5\. Critical Reflection**

In Part 1, we thought an allergen warning on each Mystery Bag would go a long way towards protecting buyers. At checkout, though, “Replace with alternative if available” was already selected (E26–E31). Suppose a buyer had asked the bakery about a particular bag and was satisfied with its answer. If the bag sold out, how much of that reassurance would carry over to the replacement? We had been too quick to assume that someone willing to let a baker choose the pastries was also willing to let the baker replace the order.
Clause 1.03 of the Software Engineering Code of Ethics asks engineers to have good grounds for believing that the software they approve is safe (ACM/IEEE-CS, 1999). Reading it alongside clause 1.02, which requires engineers to weigh competing interests against the public good, made us take the bakery’s position more seriously. A baker may only know what is left at closing time. Even so, the Code leaves us with a difficult question about who gets to decide how much uncertainty is acceptable.
The tension between the two theories became clearest when we imagined that the buyer could no longer be reached. On utilitarian grounds, a replacement might save a wasted trip and keep food from being thrown away, although even a small chance of a severe allergic reaction could outweigh those gains. Deontology drew our attention to whose permission mattered. Even if most buyers welcomed a replacement, their preferences could hardly authorise one on someone else’s behalf. We would therefore favour a refund when the buyer has given no express permission, accepting that the bakery might lose the sale.
That reasoning also made us reconsider our own recommendation to let buyers hide Mystery Bags. Why should anyone have to disclose an allergy to do so? Clause 3.12 on privacy helped us see how easily a safety feature could invite unnecessary disclosure. Buyers could simply hide these listings without giving a reason.
We stopped before payment, so we cannot say whether vendors contact buyers before substituting an item. We came to see that an engineer could have grounds to raise a concern well before having proof of harm. Under clause 2.07, we would flag the preselected option to management, explain where our evidence ends, and ask how vendors handle unavailable orders. We would also test whether buyers understand the choice they are making before they pay.


## **6\. Recommendations for Improving Ethical Standing**

*Target: about 400 words, plus the table. Each recommendation must come from our analysis and be grounded in a theory, not generic advice. Say what it costs or trades off, since that makes it practical.*

| Recommendation | Issue addressed | Grounded in (theory and clause) | Trade-off or cost | Who acts |
| ----- | ----- | ----- | ----- | ----- |
| \[e.g. allergen and halal tags on listings, plus a filter\] | Allergens | \[Deontology; 1.03, 1.04\] | \[Extra effort for vendors\] | \[ReMeal developers\] |
| \[e.g. automatic refund if food is sold out or the shop is closed at pickup\] | Refunds |  |  |  |
| \[e.g. hygiene certificate required at vendor signup\] | Food quality |  |  |  |
| \[e.g. TLS encryption in transit\] | Data protection |  |  |  |
| \[e.g. report food eaten, not just bags sold\] | Waste |  |  |  |

\[Write here: explain the two or three most important recommendations in prose, why the theories support them, and which to prioritise.\]

## **References**

## **Appendices**

*Appendices don't count toward the word limit.*

### **Appendix A: Evidence log**

| ID | Date | App version and device | What it shows | Used in section |
| ----- | ----- | ----- | ----- | ----- |
| E1 |  |  |  |  |
| E2 |  |  |  |  |
| E3 |  |  |  |  |

### **Appendix B: App review coding**

On 4 December 2026, the Malaysian Google Play listing returned 22 written reviews dated 29 May 2024 to 19 September 2026. Apple’s Malaysian review feed returned 12, dated 18 February 2025 to 1 September 2026 (ReMeal, n.d.-e, n.d.-f). Both searches used the consumer app and newest-first ordering. All 34 comments returned were included, including brief comments and those in Malay. Star ratings without text were excluded. Storefronts can return different selections, so these figures describe the comments retrieved, not all ReMeal users.
The table gives a provisional, AI-assisted classification. Each comment counts once, under its main concern or reason for praise. When a comment covered several topics, the title or the problem the reviewer wanted fixed guided the choice. A complaint that a meal was expensive counted under value for money unless the reviewer also questioned the advertised comparison price. G and A identify anonymised Google Play and App Store records, respectively.
Limited choice or delivery was the main concern in 13 comments. One reviewer questioned the comparison prices, a concern examined in Appendix C. No comment focused mainly on food safety, although one mentioned shelf life. The support example describes a successful intervention at pickup and says nothing about refund outcomes.
Two independent coders have not yet checked these classifications. The proposed check uses the same 20 comments for both coders, 13 from Google Play and seven from Apple. Each coder assigns one theme without seeing the other’s answers or the provisional codes. Agreement is the number of matching pairs divided by 20, recorded before discussing disagreements. No agreement score is claimed.


| Theme | Google Play count | App Store count | Example (paraphrased, anonymised) |
| ----- | ----- | ----- | ----- |
| Price honesty | 1 | 0 | G01 questioned whether prices rose before a discount. |
| Food quality or safety | 0 | 0 | A07 mentioned shelf life but focused on price. |
| Refunds and support | 0 | 1 | A01 described support finding another entrance for pickup. |
| App Bugs | 2 | 0 | G10 reported that the app rejected a matching address and location. |
| Vendor or delivery availability | 12 | 1 | G05 could find only one seller nearby. |
| Value for money | 4 | 6 | A03 welcomed a buffet deal. G14 felt the trip outweighed the saving. |
| Waste reduction | 0 | 3 | A06 questioned how ordinary food offers prevented waste. |
| Ease of use | 1 | 1 | G08 found pickup coordination confusing. A05 found ordering easy. |
| General praise | 2 | 0 | G18 praised the app without giving a reason. |
| Total | 22 | 12 | 34 written reviews |

### **Appendix C: Price check**

On 4 December 2026, we compared four boxes listed for collection at Miss Shortcakes on Jalan Ampang (ReMeal, n.d.-g) with the bakery’s online catalogue (Miss Shortcakes, n.d.). We matched the number of cupcakes and the range, regular or premium. We excluded buffet tickets and Mystery Bags, as we wanted to compare a known quantity of food. All prices are in RM. The last column shows how much ReMeal’s crossed-out price exceeded the bakery’s price.
All four offers were below the bakery’s listed prices, though the saving was smaller than the advertised 30%. For four premium cupcakes, the RM37.80 offer was 30% below ReMeal’s RM54.00 reference price but only 25.9% below the bakery’s RM51.00. 

| Cupcakes per Box | Remeal Original Price | Remeal Offer | Bakery Price | Difference |
| ----- | ----- | ----- | ----- | ----- |
| 4 regular | 45.00 | 31.50 | 43.00 | +2.00 |
| 12 regular| 133.00 | 93.10 | 132.00 | +1.00 |
| 4 premium | 54.00 | 37.80 | 51.00 | +3.00 |
| 6 premium | 80.00 | 56.00 | 77.00 | +3.00 |

### **Appendix D: Changes to ReMeal's documents since Part 1**

We compared the points recorded in Part 1 with the public documents available on 4 December 2026. The Terms and Privacy Notice still carried the revision dates recorded on 27 October. Without complete dated copies of both versions, we could compare the provisions we had cited but could not rule out edits elsewhere.
Terms and Conditions (ReMeal, 2024a). The page still gives 21 May 2024 as its revision date. Section 5.3 directs buyers with dietary restrictions to the vendor, and §§5.7–5.8 tie the right to cancel and obtain a refund to whether the vendor has accepted the order. On rereading §7.2.2, we found that the exclusion for unreasonable pickup delays applies when the buyer caused the delay. Section 6.10 also addresses payment disputes, and the seller guide describes refunds after completion (ReMeal, n.d.-d). Our earlier account overstated how widely the exclusion applied.
Privacy Notice (ReMeal, 2024b). The notice still gives 9 June 2024 as its revision date. Sections 1 and 3 describe possible collection and disclosure, including allergy information volunteered to customer care. Section 7 describes protective measures without specifying how each transmission is secured. A separate provision in the Terms (§2.2) explains that users can request account deletion by email, even though no deletion control appeared in E07.
Google Play Data safety (ReMeal, n.d.-e). The Malaysian listing showed an app update on 1 December 2026. Its developer declaration still read “Data isn’t encrypted” and said users could request deletion. The app-update date does not date a change to the declaration. This web check neither verifies network traffic nor supplies the missing Android screenshot E17.
We found no confirmed change to the provisions compared. The refund and deletion details change our interpretation of the earlier evidence. We cannot date them as new policies.

### **Appendix E: Mystery Bags category audit**

On 16 November 2026, between 14:22 and 14:23, the tester recorded 38 identifiable entries in the Mystery Bags list (E18–E24). One partly visible entry was excluded because its outlet and price were cut off. The sample covers 10 brands and 22 outlet labels. Only 13 entries were available to order. We retained the 22 sold-out entries and three from closed outlets because buyers could still see their descriptions.
None of the 38 entries showed explicit allergen information or halal status in the list view. Ten gave examples of possible contents, 18 named a type or quantity of food and 10 gave no indication of what was inside. All 10 in that last group belonged to Gula Cakery, so the same wording across outlets accounts for much of the pattern. With 22 descriptions truncated, we cannot extend these findings to every product detail page or infer the food’s halal status.
The six checkout examples cover five products from the Mystery Bags category and Buffet in a Box. E15 and E25 show the same product on different days. We counted it once. All six had replacement preselected, but the walkthrough ended before payment.



