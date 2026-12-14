# Medic App

A fast medicine delivery app for India (like Blinkit, but for medicines). A user opens the app, sees licensed medical stores nearby, finds the medicine they need, and gets it delivered in under 30 minutes.

> **Not legal advice.** These notes are planning material. Have a lawyer who knows Indian pharmacy law review the final setup before launch.

## The idea in one line

We are a **marketplace**, not a pharmacy. Local licensed stores sell and dispense; we connect users, stores, doctors and delivery partners.

## The two blockers, and how we solve them

| Blocker | Solution | Details |
|---|---|---|
| Prescriptions (legal) | Marketplace model + store pharmacist approves every Rx + free in-app doctor call when the user has no prescription | [docs/01_LEGAL_AND_PRESCRIPTIONS.md](docs/01_LEGAL_AND_PRESCRIPTIONS.md), [docs/02_NO_PRESCRIPTION_FLOW.md](docs/02_NO_PRESCRIPTION_FLOW.md) |
| Delivery (logistics) | No own fleet: store's own delivery boy first, delivery companies with APIs as backup, Rapido only as a later partnership | [docs/03_DELIVERY.md](docs/03_DELIVERY.md) |

## Documents

1. [Legal setup and prescriptions](docs/01_LEGAL_AND_PRESCRIPTIONS.md)
2. [User has no prescription (day and night)](docs/02_NO_PRESCRIPTION_FLOW.md)
3. [Delivery without our own logistics](docs/03_DELIVERY.md)
4. [Telemedicine partners with APIs](docs/04_TELEMEDICINE_PARTNERS.md)
5. [Making it work: product, MVP and launch plan](docs/05_PRODUCT_AND_LAUNCH.md)
6. [Competitors: who already delivers medicines fast](docs/06_COMPETITORS.md)
7. [Business model: can we make a profit?](docs/07_BUSINESS_MODEL.md)
8. [Free inventory / billing software for stores](docs/08_STORE_INVENTORY_SOFTWARE.md)
9. [Medicines we will NOT sell](docs/09_BLOCKED_MEDICINES.md)
10. [Verdict + 30-day test before building](docs/10_VERDICT_AND_VALIDATION.md)
11. [Cost estimate](docs/11_COST_ESTIMATE.md)
12. [App flows: customer, store, doctor, delivery, admin (diagrams)](docs/12_APP_FLOWS.md)

## Key findings so far

- **Fast medicine delivery already exists** (Zepto, Blinkit, Apollo, Plazza...), but only in parts of big cities. Smaller cities and night delivery are open.
- **10 km can't be 10 minutes.** Promise under 30 minutes from stores within ~3 km; use 10 km only as a backup.
- **Profit comes from monthly medicines, generics and ads**, not small urgent orders. Break-even ≈ 500 orders/day in one city (estimate).
- **Live stock:** free billing app for stores with no software, a sync tool for Marg users, and "request and confirm" for the rest. Never force stores to switch.
- **Blocked medicines:** Schedule X, NDPS narcotics/psychotropics (e.g. alprazolam, codeine, tramadol), banned FDCs, samples/expired: never sold. Abortion pills, chemo, steroids: not at first.
- **Verdict:** real problem, worth building only in a focused way (tier 2 city, night, monthly medicines). Run a 30-day WhatsApp pilot before building the app.
- **Cost (estimate):** if we build it ourselves on free tiers, **≈ ₹30–60k to start + ₹5–15k / month (≈ ₹1.5–2.5 lakh first year)**. Hiring a team costs far more; only do that after orders prove the idea.

## Team

Founders are engineers: we build the app and the pharmacy software ourselves, do the ground work (store onboarding) ourselves, and have legal help in the family. Cash needed in year one ≈ ₹1–2 lakh ([11](docs/11_COST_ESTIMATE.md)).

## Status

Planning stage (Dec 2026). No code yet.
