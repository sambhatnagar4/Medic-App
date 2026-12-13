# 5. Making it work: product, MVP and launch plan

## The real problem: stock data

Most chemists don't keep live stock online, so "find the medicine near me" can't rely on a stock database at first.

- **Phase 1: request and confirm.** The user searches for a medicine, nearby stores get a request, and the **first store to confirm** it has the medicine gets the order.
- **Phase 2: live stock.** Connect to the stores' billing software (Marg ERP, GoFrugal, etc.) to show real-time availability.

## Apps to build

| App | Main features |
|---|---|
| **Customer app** | Find stores within 10 km, open-now filter, search medicines, prescription upload, in-app doctor call, payment, live tracking, Call 108/112 for emergencies |
| **Store app** | Receive and accept orders, approve or reject prescriptions (pharmacist), mark packed, stock (later), payouts |
| **Doctor panel** | Usually provided by the telemedicine partner through its API; receives consult requests and sends e-prescriptions |
| **Admin panel** | Store onboarding and licence checks, medicine categories (OTC / H / H1 / blocked), orders, disputes, reports |

## Launch plan

1. **Start small:** one area, **30–50 stores** close together, plus a few 24-hour chemists.
2. Sign up one telemedicine partner (see [04](04_TELEMEDICINE_PARTNERS.md)).
3. Delivery: store's own riders plus one delivery API as backup (see [03](03_DELIVERY.md)).
4. Prove orders, prescription approval and delivery work in that area.
5. Then expand area by area.

## Revenue

- **5–10% commission** from the store on each order.
- **Delivery fee** from the user.
- Later: a **monthly plan** for stores (visibility, analytics, stock tools).

## Open questions

- [ ] Lawyer review of the marketplace model and store agreement.
- [ ] Quotes from 1Rx and Eka Care.
- [ ] Which city and area to pilot in.
- [ ] Doctor call: free for the user, or ₹49–99 waived on order?
- [ ] Approach Rapido for a B2B delivery partnership.
