# Corporate Governance: A Lawyer’s Perspective · Lecture Notes

## Topic: "Governance Is a Design Constraint" — The 5 Stages of a Company’s Life

*(Guest Lecture by Raghu Vinayak Sinha · Corporate & Disputes Lawyer)*

> **Quick Summary:** Governance is not paperwork you do after building. It is a **design constraint** like cost or safety. This lecture walks through **5 company stages** (Ideation → Incorporation → Funding → Expansion → IPO/Exit) plus **3 modern compliances** (AI, Privacy, IP) with real Indian court cases.

---

## 🦅 Bird's-Eye View

```mermaid
flowchart LR
  P["3 Propositions\nLaw catches up · Compliance priced\nFix cost rises at every stage"] --> S1["1. Ideation\nIP · Vesting · NDA · Name\n(PhonePe v Ezy Services)"]
  S1 --> S2["2. Incorporation\nPvt Ltd · Domicile · AoA vs SHA\nIP Assignment · Hygiene"]
  S2 --> S3["3. Funding\nDiligence · Term Sheet\n(BharatPe · GoMechanic)"]
  S3 --> S4["4. Expansion\nDelegation · RPTs · Licences\n(Infosys · Vicco)"]
  S4 --> S5["5. IPO / Exit\nOffer Doc = Confession\nPromoter ESOP (1 yr)"]
  S5 --> M["Modern Compliances\nAI (IT Rules Feb 2026, EU)\nPrivacy (DPDP ₹250cr, GDPR 4%)\nIP (ANI v OpenAI Jul 2026)"]
```

### Key Legal Thresholds & Numbers
* **LLP → Company Conversion Time:** **3–6 months**
* **Promoter ESOP Rule (SEBI 2025):** Keep/exercise options granted **≥ 1 year** before filing DRHP
* **AI Takedown (India IT Rules, 20 Feb 2026):** **2 hrs** on notice · **3 hrs** on court/govt order
* **EU AI Act Transparency Penalty:** Up to **€15M** or **3%** global turnover *(enforceable Aug 2026)*
* **Privacy Penalties:** India **DPDP Act 2023** up to **₹250 crore** *(substantive duties May 2027)* · **EU GDPR** up to **4%** global turnover (**72-hr** breach clock)

---

## 🎯 Quick Exam Revision & Mnemonics Sheet

1. **3 Opening Propositions:** **L-C-C**

   * **L**aw catches up (and looks backwards).
   * **C**ompliance is Priced, not optional (small cost now, valuation discount later, penalty at the end).
   * **C**ost of the fix rises at every stage (*a signature → a warranty → a discount → a dead deal*).
2. **5 Company Stages:** **I-I-F-E-I**

   * **I**deation → **I**ncorporation → **F**unding → **E**xpansion → **I**PO or Exit
3. **4 Governing Documents:** **A-S-R-M**

   * **A**rticles of Association (rulebook; binds the company & future buyers)
   * **S**hareholders’ Agreement (private contract; binds only signatories)
   * **R**esolutions (recorded permission to act)
   * **M**inute books & statutory registers (the company’s memory/evidence)
4. **5 Golden Rules That Survive Every Stage:**

   1. Write it down while everyone still agrees.
   2. Separate ownership from control, deliberately (vesting!).
   3. Somebody independent has to be able to look.
   4. Say the same thing everywhere (consistency is a defence).
   5. Ask early, while the answer is still cheap.

---

## Opening: Three Core Propositions

1. **The law catches up:** You can move faster than regulation for a while, never permanently. Every rule exists because someone caused damage earlier — and when law arrives, it looks **backwards**.
2. **Compliance is priced, not optional:** You don’t choose *whether* to pay; you choose *when* (small cost now, valuation discount later, or penalty at the end).
3. ******C****ost of the fix rises at every stage:** e.g., a missing IP assignment costs **one signature** at ideation, a **warranty/indemnity** at funding, and a **killed deal** at exit.

---

## Stage 01: Ideation (Before the Company Exists)

* **Key Question:** *Who owns what we are making, and what have we promised each other?*
* **Core Points:**

  1. **Who owns the code?** Employment contracts often assign work to your employer (and universities may too). **Employees** → work usually belongs to employer. **Contractors/freelancers** → they **keep ownership** unless there is a **written assignment**. Paying an invoice does **not** buy IP.
  2. **Ownership vs. Control:** Equity carries **both** — *ownership* (share of value) and *control* (voting/blocking say). Giving equity outright on Day 1 creates **"dead equity"** if advisors or hires leave. **Fix:** vesting over time.
  3. **Confidentiality:** An **idea is not property**. India has **no standalone trade secrets statute**, so an **NDA/confidentiality agreement** is the entire remedy.
  4. **The Name:** Search the trademark register before committing. Rebranding years later is far costlier.

  * *At this stage you can own 3 things:* **a secret, a promise, and a name.**

### Case Study: *PhonePe v. Ezy Services* (Delhi High Court, 15 April 2021)

* PhonePe sued BharatPe over the suffix **"Pe"**.
* **Court refused the injunction:** *"Pe"* is a misspelling of *"pay"* (descriptive word). Misspelling a descriptive word doesn’t create a monopoly. Marks are compared **as a whole** (*PHONEPE* vs *BHARATPE*).
* **Lesson:**
  * *Descriptive names* (Book My Show, Just Dial, Sugar Free): easy to market, hard to defend.
  * *Arbitrary/invented names* (Zomato, Swiggy, Amul, Apple): protectable from Day 1.

---

## Stage 02: Incorporation (Choosing the Container)

* **Key Question:** *Which entity, in which country, and has everything been signed over to it?*
* **Five Decisions With Long Half-Lives:**
  1. **Entity form:** Investors prefer a **Private Limited Company** (clean equity classes, ESOPs, easy share transfer).
  2. **Domicile:** India, Delaware, or Singapore (sets investors, tax, exit route, regulator). Cheap to choose, expensive to undo.
  3. **Founders’ Agreement into the Articles:** A side letter binds only signers. Vesting, veto rights, and transfer limits must be copied into the **Articles of Association**.
  4. **IP Assignment Deeds:** From every founder, employee, contractor, and intern — signed, dated, and covering **pre-incorporation work**.
  5. **Statutory hygiene from Day 1:** Board minutes, registers, filings, auditor, PF/ESIC, POSH committee at 10+ employees.
* **Converting LLP → Company:** Needed when investors want preference shares, ESOPs, big tenders, or an IPO. Takes **3–6 months** (consents, fresh registrations, reassigning contracts, stamp duty/tax).

### Which Document Actually Governs?

| Document                                 | What It Is                   | Who It Binds                              | Key Error / Tip                                                  |
| :--------------------------------------- | :--------------------------- | :---------------------------------------- | :--------------------------------------------------------------- |
| **Articles of Association (AoA)**  | Company’s public rulebook   | Company, all shareholders & future buyers | If a right isn’t in the AoA, the company isn’t bound by it     |
| **Shareholders’ Agreement (SHA)** | Private contract             | Only the people who signed it             | **Copy key SHA terms into the AoA!**                       |
| **Resolutions**                    | Recorded permission to act   | Governs validity of company actions       | Acts without proper board/shareholder approval can be challenged |
| **Registers & Minute Books**       | Company’s memory / evidence | Crucial proof in court/disputes           | Hard to prove something happened if it’s not recorded           |

---

## Stage 03: Funding (Control Changes Hands)

* **Key Question:** *What are we giving up, and when does the money actually arrive?*
* **What Investors Check (Diligence):** Cap table & allotments · board minutes & filings · written IP assignments · employment/contractor/ESOP agreements · related-party contracts · litigation/tax/licences · customer contracts.
* **What Founders Should Check:** Payment schedule (lump sum vs. tranches & conditions) · fully diluted ownership (ESOP pool + convertibles) · board control · reserved matters · exit/liquidation preference.
* *Note:* A **term sheet** is almost entirely **non-binding**. Money commits only when definitive agreements are signed.

### Case Study 1: BharatPe & Ashneer Grover (2022–24)

* **Timeline:** Jan 2022 audio leaked → board orders independent review → Mar 2022 Grover resigns → May 2022 company invokes SHA to claw back restricted shares → 2022–24 litigation across 4 forums (High Court, police, NCLT, arbitration) → Sep–Oct 2024 **settlement** (exits cap table, claims withdrawn).
* **What did the work:** (1) Board authority to order an independent review over a sitting founder’s objection, (2) **restricted share / "bad leaver" clauses** drafted years earlier, (3) arbitration & exit machinery.
* **Lesson:** *Governance documents are written in good weather and used in storms.* (Since it settled, no court ruled on the allegations — they remain allegations.)

### Case Study 2: GoMechanic (January 2023)

* Diligence audit for a new round reported **inflated revenue** and **non-existent garages**.
* Co-founder admitted *"grave errors in judgement as we followed growth at all costs."*
* Round collapsed, ~70% staff laid off, distress sale.
* **Lesson:** The audit created **no new facts** — it was just the first time someone outside looked. **Internal audit exists so diligence isn’t the first time.**

---

## Stage 04: Expansion (Informal Controls Stop Working)

* **Key Question:** *Who is allowed to decide what, and who is allowed to check?*
* **Six Things That Break at Scale:**
  1. **Delegation of authority** (who can sign what, up to what value)
  2. **Related-party transactions (RPTs)** — lawful if **disclosed, approved by disinterested people, and at arm’s length**
  3. **Subsidiaries / going abroad** (FX rules, transfer pricing, foreign tax/labour/privacy laws)
  4. **Sector licensing** (finance, insurance, health, food, education — regulated earlier than you think)
  5. **Employment at scale** (POSH, PF/ESIC, contract labour, moonlighting, clear ESOPs)
  6. **First real independent director** (someone who can say *"no"* to the founder without losing their livelihood)

### Two Positive Cases Where Process Saved the Company

1. **Infosys (2019–20):** Anonymous whistleblower alleged inflated results. Complaint went straight to the **Audit Committee** (not the accused executives). Independent counsel investigated and found no misconduct; US SEC closed its inquiry. *Lesson: The value is that an **independent channel** makes exoneration believable.*
2. **Vicco Laboratories (excise classification):** Government claimed turmeric cream/tooth powder were taxable *cosmetics*. Vicco proved they were *ayurvedic medicaments* through decades of **total consistency**: drug licence, recognised ayurvedic texts, labels, packaging, and the famous jingle. *Lesson: Your deck, website, marketing, and legal filings must all say the same thing.*

---

## Stage 05: IPO or Exit (Everything Is Read at Once)

* **Becoming public:** Convert to public limited company; SEBI eligibility rules; founders become **promoters**. *(2025 update: promoters may keep/exercise ESOPs granted at least **1 year** before filing the DRHP.)*
* **Life after listing:** Continuous material-event disclosures · board & committee mandates · insider trading code · active regulator.
* **Offer document = a confession:** Every unfixed problem (missing IP, RPTs, litigation, notices) becomes a printed **risk factor**.
* **Arithmetic of governance debt:** In a trade sale, gaps turn into **warranties, indemnities, escrow holdbacks (e.g., 18 months), or price discounts**.

---

## Modern Compliances: Already Binding Today

| Area                                   | Core Problem                                              | Core Solution                                                                                  | Key Laws & Cases                                                                                                                                                                                                                                                                                                                                                                |
| :------------------------------------- | :-------------------------------------------------------- | :--------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Artificial Intelligence (AI)** | Software writes, clones voices, makes automated decisions | Disclose machine involvement · watermark/label output · keep human override · fast takedown | **India IT Rules (20 Feb 2026):** label AI content; 2-hr notice / 3-hr court takedown; safe harbour at stake. **EU AI Act:** transparency enforceable Aug 2026 (up to €15M or 3% turnover); high-risk regime deferred to Dec 2027/Aug 2028. **Personality Rights Cases:** Anil Kapoor (2023), Jackie Shroff (2024), Arijit Singh (2024), Asha Bhosle (2025). |
| **Privacy & Personal Data**      | Personal data sits across countless pipelines & backups   | Lawful basis · collect only what you need · find every copy · delete on request             | **India DPDP Act 2023:** rules notified Nov 2025; substantive duties May 2027; penalty up to **₹250 crore** (startup exemptions discretionary, not automatic). **US:** patchwork + enterprise contracts. **EU GDPR:** highest bar (lawful basis, 72-hr breach clock, up to **4% global turnover**). *Rule: Build to EU standard.*              |
| **Intellectual Property (IP)**   | Intangible assets built by many hands, OSS & AI tools     | Written assignments from everyone · licence inputs · track provenance                        | **4 assets:** Trademarks (brand), Copyright (code/content — watch contractors!), Patents (technical effect in India, don’t publish early!), Trade Secrets (NDA/contract only). Watch **open-source copyleft** licences.                                                                                                                                           |

### Case Study: *ANI Media v. OpenAI* (Delhi High Court, 24 July 2026)

* India’s first major judicial engagement with copyright in AI training (**interim order, not final judgment**).
* **Court refused interim injunction**, holding on these facts:
  1. Training looked like **fair dealing** and did not substitute for ANI’s market.
  2. Copyright protects **expression, not underlying facts**.
  3. Outputs looked like **live retrieval** (some articles postdated training).
  4. **Indian courts have jurisdiction** even with servers abroad, because service is offered to Indian users.
* *Practical advice:* License inputs where possible · keep dataset records · get vendor indemnities · maintain incident/evaluation logs.

### Classroom Case: "Funding Round Closing on Friday" (Quick Answers)

1. **Deal-killer:** Missing written **IP assignment** from the freelance developer (hardest to fix under time pressure; investors won’t buy what you may not own).
2. **Biggest regulatory risk:** Undisclosed AI candidate scoring in **Europe** (high-risk territory + active EU transparency rules).
3. **Deepest engineering problem:** Applicant CVs with **no deletion path** (schema decision; takes months to retrofit).
4. **Textbook RPT:** Server capacity bought from founder’s brother’s company with no contract/disclosure (must disclose, document, get disinterested approval).

---

## Five Rules That Survive Every Stage

1. **Write it down while everyone still agrees.**
2. **Separate ownership from control, deliberately** (vesting for founders, advisors, senior hires).
3. **Somebody independent has to be able to look** (audit, committee, whistleblower channel).
4. **Say the same thing everywhere** (website, deck, filings, privacy policy).
5. **Ask early, while the answer is still cheap.** *(Most expensive 4 words: "we will fix it later".)*

---

## Worked Numerical Example (Penalty Exposure Comparison)
Suppose an Indian SaaS startup has global annual turnover of **₹500 crore** (~€55M):
* **Under India DPDP Act 2023 (security failure):** Maximum statutory penalty = **₹250 crore** (fixed cap).
* **Under EU GDPR (if selling to EU users):** Maximum penalty = `4% × ₹500 crore = ₹20 crore` *(or €20M/4% worldwide turnover, whichever is higher for larger breaches)*, with a **72-hour** breach notification clock.
* **Under EU AI Act (transparency breach):** Maximum penalty = `3% × ₹500 crore = ₹15 crore` *(or €15M, whichever applies)*.
* **Takeaway:** Building to the **EU standard from Day 1** protects against all three regimes at once.

---

## Full-Coverage Check: 3 Questions & Answers

#### Q1. Explain the three opening propositions and walk through the key legal governance decisions across Ideation, Incorporation (AoA vs SHA), and Funding (using PhonePe, BharatPe, and GoMechanic).
**Answer:**
* **3 Propositions:** (1) The law catches up (and looks backwards), (2) Compliance is priced, not optional, (3) The cost of fixing rises sharply (`signature → warranty → discount → dead deal`).
* **Ideation:** Employee IP → employer; **contractor keeps IP** unless assigned in writing. Use **vesting** to avoid "dead equity". Idea ≠ property (use NDA). *PhonePe v. Ezy Services (2021):* descriptive names ("Pe" = pay) are hard to defend; arbitrary names (Zomato, Swiggy) are strong.
* **Incorporation:** Private Ltd, deliberate domicile, **copy key SHA terms into the Articles of Association (AoA)** (SHA binds only signers; AoA binds company & future buyers), IP assignments for pre-incorporation work, statutory hygiene.
* **Funding:** Term sheet is mostly non-binding. *BharatPe (2022–24):* independent board review + bad-leaver clawback + arbitration worked (settled). *GoMechanic (2023):* diligence audit uncovered inflated revenue — internal audit exists so diligence isn't the first time someone looks.

#### Q2. What breaks during Expansion and IPO/Exit, and what do Infosys and Vicco Laboratories teach about building governance that works before a crisis?
**Answer:**
* **Expansion:** Delegation of authority, RPTs (disclose, disinterested approval, arm's length), overseas subsidiaries, sector licences, employment at scale, **first real independent director** who can say "no".
* **IPO / Exit:** Offer document is a **confession** (unfixed gaps become printed risk factors); promoters may keep ESOPs granted **≥1 year** before DRHP; trade sales price governance debt as warranties, indemnities, **escrow holdbacks**, or discounts.
* **Infosys (2019–20):** Whistleblower went to the **Audit Committee**, not accused executives → independent counsel cleared it → exoneration was believable.
* **Vicco Laboratories:** Consistent drug licence, ayurvedic texts, labels, and jingle proved products were medicaments, not cosmetics. *Consistency is a defence.*

#### Q3. Summarize the three modern compliances (AI, Privacy, IP) already binding on startups, including ANI Media v. OpenAI (July 2026) and the five golden rules.
**Answer:**
* **AI:** India IT Rules (20 Feb 2026: label AI, 2-hr/3-hr takedowns, safe harbour at stake); EU AI Act (transparency Aug 2026, up to €15M/3%); Indian personality rights injunctions (Anil Kapoor, Jackie Shroff, Arijit Singh, Asha Bhosle).
* **Privacy:** Build to **EU GDPR** standard (lawful basis, 72-hr breach clock, deletion, 4% turnover) to also cover US patchwork/contracts and India's **DPDP Act 2023** (rules Nov 2025, duties May 2027, up to ₹250 cr penalty).
* **IP:** Written assignment from everyone (including contractors), watch **open-source copyleft**, protect trade secrets via NDA/contract. *ANI Media v. OpenAI (Delhi HC, Jul 2026, interim order):* training looked like fair dealing on those facts; copyright protects expression not facts; **Indian courts had jurisdiction** because service reached Indian users.
* **5 Golden Rules:** Write it down while everyone agrees · Separate ownership & control (vesting) · Independent check · Say the same thing everywhere · Ask early while it's cheap.
