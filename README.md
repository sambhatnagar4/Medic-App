# Medic App

A hyperlocal medicine app for India. A user opens the app, sees licensed medical stores within **10 km**, finds the medicine they need, and gets it delivered.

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

## Status

Planning stage (Dec 2026). No code yet.
