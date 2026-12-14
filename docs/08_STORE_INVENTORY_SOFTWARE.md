# 8. Free inventory / billing software for stores

**Idea:** give every medical store our own software. They use it for their stock and sales, so we can see live stock and show "available now" in the app.

**Verdict:** good idea, because it solves our biggest problem (stock data). But **don't force stores to switch.** Make our software easy to adopt and connect to their old software for stores that won't switch.

## Why it's good

- **Live stock** for every store, so the app can show "available now".
- **Stores get locked in**, which makes it hard for Zepto or Blinkit to take them.
- **Paid add-ons later** (see [07](07_BUSINESS_MODEL.md)).

## Why it's hard

1. **Stores won't type in every sale by hand.** Stock must update itself whenever the store makes a bill, so our software must be a full **billing system**, not just a stock list.
2. **Most stores already use billing software.** Marg says about 1.75 lakh chemists use it. Their GST billing, accounts and distributor purchases all live in it, so switching is painful.
3. **A pharmacy billing system needs a lot:**
   - Batch and expiry tracking
   - H1 register
   - GST bills
   - Purchase entry from distributor bills
   - Returns and credit (udhaar)
   - Barcodes
   - Works offline
4. **Stores fear sharing data.** They worry we'll pass it to rival stores or use it to compete with them.
5. **Competition already exists:** Vyapar (free basic version), eVitalRx, PharmaDesk, Marg and others.

## Plan: a mix

| Store type | What we do |
|---|---|
| **Uses paper or no software** (many small stores) | Give **our free billing app**. Stock updates itself with every bill. |
| **Uses Marg or other software** | Don't force a switch. Use a **small sync tool** that reads their stock and sends it to us. |
| **Won't do either** | Use **"request and confirm"**: the store taps "Yes, I have it" for each order. |

## Making stores trust us

- **Free forever** for billing.
- **Saves them time:** scan the distributor's bill photo to add stock, expiry alerts, reorder suggestions.
- **Written promise in the store agreement:**
  - The data belongs to the store.
  - We never show one store's data to another store.
  - We never sell it to anyone.
  - We use it only to show "available" in the app.

## Order to build

1. Customer app + store app with **"request and confirm"** (see [05](05_PRODUCT_AND_LAUNCH.md)).
2. **Free billing app** for small stores with no software.
3. **Sync tool** for Marg and other software users.

## Sources

- [Marg ERP – pharmacy software](https://margcompusoft.com/retail/pharmacy_software.html)
- [Vyapar – pharmacy billing](https://vyaparapp.in/free/billing-software-for-retail-shop/pharmacy)
- [Adrine – top 10 pharmacy billing software 2026](https://www.adrine.in/blog/top-10-pharmacy-billing-software-india-2026)
- [PharmaDesk – software for small stores 2026](https://www.pharmadesk.in/blog/best-pharmacy-software-india-2026)
