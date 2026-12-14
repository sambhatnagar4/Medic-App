# 9. Medicines we will NOT sell

> **Not legal advice, and not a complete list.** The names below are **examples**. Build the real blocklist from the official lists (see the end of this page), have a lawyer or pharmacist check it, and update it whenever the government changes the rules.

Three levels:
- **Level A: never sell (law).** Blocked in the app. Users can't search, upload or order them.
- **Level B: don't sell at first (our choice).** Legal with a prescription, but too risky for a delivery app at the start.
- **Level C: sell only with strict checks.**

---

## Level A: never sell (law)

### A1. Schedule X drugs (Drugs and Cosmetics Rules)
High abuse risk, with special licence and record rules. The teleconsult doctor also **cannot prescribe** these (Telemedicine Guidelines 2020, prohibited list).

Examples: methylphenidate (Ritalin), amphetamine, dexamphetamine, methamphetamine, secobarbital, pentobarbital, amobarbital, meprobamate, ketamine.

### A2. Narcotic drugs (NDPS Act 1985)
Examples: morphine, fentanyl, pethidine, methadone, buprenorphine, **codeine** (including codeine cough syrups).

### A3. Psychotropic substances (NDPS Act)
Examples:
- **Benzodiazepines:** alprazolam, clonazepam, diazepam, lorazepam, nitrazepam
- **Phenobarbitone**
- **Tramadol** (brought under NDPS)

### A4. Banned fixed-dose combinations (FDCs)
The government has banned hundreds of combination medicines (2016: 344, 2018: 328, later: 14, and more lists after that). Examples:
- Nimesulide + paracetamol (dispersible tablets)
- Amoxicillin + bromhexine
- Many combinations with nimesulide or tramadol

**Use the full gazette list from CDSCO**, not memory.

### A5. Products that are not legal to sell
- Fake or unapproved medicines and unapproved imports
- Expired medicines
- **Doctor's samples** ("Physician sample, not for sale")
- Products without a valid batch number or MRP

---

## Level B: don't sell at first (our choice)

| Medicine | Why |
|---|---|
| **Abortion pills** (mifepristone, misoprostol kits) | Allowed only under a registered doctor's supervision (MTP Act). Big legal and safety risk. |
| **Cancer / chemotherapy drugs** | Need a specialist, special handling, very costly. |
| **Hospital-only injectables** (anaesthesia, IV drugs) | Given only in a hospital. |
| **Anabolic steroids / testosterone injections** | Widely misused (gym use). |
| **Pregabalin, zolpidem and similar sleep / nerve drugs** | High misuse; some states crack down on sales. |

Revisit these after the legal review, once the prescription checks are proven.

---

## Level C: sell only with strict checks

| Medicine | Rule |
|---|---|
| **Schedule H1** (some antibiotics, anti-TB drugs) | Valid prescription only; the store keeps the H1 register (patient, doctor, quantity). |
| **Isotretinoin** (acne) | Prescription from a doctor only; can cause birth defects. |
| **Cold-chain items** (insulin, vaccines) | Only stores with a fridge; cold box in delivery. |
| **Antibiotics in general** (Schedule H) | Prescription or in-app doctor call; no "repeat order" without a new prescription. |
| **Limits** | Max quantity per order and per month for prescription medicines; flag users who order the same drug again and again. |

---

## How the app enforces this

1. **Medicine master list:** every medicine carries a tag: `OTC`, `H`, `H1`, `BLOCKED_LAW`, `BLOCKED_POLICY` or `STRICT`.
2. **Blocked medicines never appear** in search, and the store app can't list them for online orders.
3. **Prescription scan check:** if an uploaded prescription contains a blocked drug, that line is removed and the user is told it can't be sold online.
4. **Doctor panel:** blocked drugs can't be prescribed through the in-app doctor call.
5. **Monthly update:** an admin checks for new government ban notifications and updates the tags.

## Official sources to build the real list

- **CDSCO** (cdsco.gov.in): Schedule X, banned FDC gazette notifications
- **NDPS Act schedule** (narcotics and psychotropics), Department of Revenue / Narcotics Control Bureau
- **Telemedicine Practice Guidelines 2020**, prohibited list: [MoHFW PDF](https://covid19dashboard.mohfw.gov.in/pdf/Telemedicine.pdf)

## Reference links

- [Khaitan & Co – Telemedicine Guidelines summary](https://khaitanco.com/thought-leaderships/Telemedicine-Practice-Guidelines)
- [Mondaq – Telemedicine Practice Guidelines](https://www.mondaq.com/india/healthcare/921874/telemedicine-practice-guidelines)
- [Deccan Herald – 14 FDCs banned](https://www.deccanherald.com/amp/story/india%2Fgovt-bans-14-fixed-dose-combination-drugs-used-to-treat-cough-fever-1224533)
- [Zee News – 328 FDCs banned](https://zeenews.india.com/india/centre-bans-328-drugs-including-popular-painkiller-pills-2140700.html)
- [Maps of India – 344 FDCs banned](https://www.mapsofindia.com/my-india/government/344-fixed-drug-combinations-banned-by-health-ministry)
