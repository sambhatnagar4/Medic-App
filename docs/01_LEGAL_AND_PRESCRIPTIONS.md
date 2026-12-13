# 1. Legal setup and prescriptions

> Not legal advice. Have a lawyer who knows pharmacy law review this before launch.

## Core principle: we are a marketplace

This is how 1mg, PharmEasy and similar apps operate.

- **The store sells, not us.** The store bills the customer under its own drug licence, and its own registered pharmacist checks the prescription and dispenses.
- **We never buy, hold or sell medicine.** No inventory, no warehouse.
- The store's name and drug licence number appear on every order and every bill.

India's e-pharmacy rules are still not final, and there is an ongoing court case about online pharmacies. The marketplace model is the safest structure today.

## Step-by-step legal checklist

### 1. Company
- Register a Private Limited company.
- Get GST registration.

### 2. Store onboarding (verify every store)
- Retail drug licence (Form 20 / 21).
- Registered pharmacist on duty (registered with the State Pharmacy Council).
- GST number.
- Signed agreement: **the store is responsible for checking prescriptions and dispensing.**

### 3. Medicine categories
| Category | Examples | Rule in the app |
|---|---|---|
| OTC (not in any schedule) | Paracetamol, ORS, antacids, balms | Order freely |
| Schedule H | Most antibiotics, many Rx drugs | Prescription required |
| Schedule H1 | Certain antibiotics, some controlled drugs | Prescription required; the store keeps the H1 register |
| Schedule X / narcotics (NDPS) | Strong sedatives, narcotics | **Blocked, never sold on the app** |

### 4. Prescription flow
1. User uploads a photo of the prescription, or gets an e-prescription from an in-app doctor call (see [02](02_NO_PRESCRIPTION_FLOW.md)).
2. The **store pharmacist approves or rejects** it in the store app **before payment is captured**.
3. Every prescription is saved.
4. Track how much has been dispensed against each prescription, so the same prescription can't be reused without limit.

### 5. Teleconsult doctors
- Only registered doctors (NMC / State Medical Council), following the **Telemedicine Practice Guidelines 2020**.
- The e-prescription must carry the doctor's name, registration number, date and signature.
- **Pay the doctor per consult, never per approval.** The doctor must be free to refuse.
- Stores must never pay doctors for sending patients to them (kickbacks).
- Teleconsult cannot be used to prescribe Schedule X / narcotics.

### 6. Payments
- Use split payments (for example Razorpay Route): the customer's money goes straight to the store, and we keep a commission.
- This also backs up that we are a marketplace and not the seller.

### 7. Policies and data
- Terms of use, privacy policy and a grievance officer, under the IT (Intermediary Guidelines) Rules 2021 and the Consumer Protection (E-Commerce) Rules 2020.
- Health data falls under the **DPDP Act 2023**: get explicit consent, store it securely, and have a plan for reporting a breach.
- Never sell above MRP.
- Make no "cure" claims in ads (Drugs and Magic Remedies Act).

## Why we can't copy the local shop

Local chemists often sell antibiotics without a prescription. The app keeps a digital record of every sale, so doing the same would leave written proof of a violation. The in-app doctor call is mandatory for prescription medicines.
