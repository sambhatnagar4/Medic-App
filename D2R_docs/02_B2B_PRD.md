# B2B PRD: wholesaler-to-retailer ordering

| | |
|---|---|
| **Status** | Draft v0.1 |
| **Date** | Dec 2026 |
| **Owners** | Founders |
| **Depends on** | Store app + billing ([08](../08_STORE_INVENTORY_SOFTWARE.md)), customer app MVP ([05](../05_PRODUCT_AND_LAUNCH.md)), 30-day pilot ([10](../10_VERDICT_AND_VALIDATION.md)) |
| **Plan doc** | [01_B2B_PLAN.md](01_B2B_PLAN.md) |

## 1. Summary

Add a **Purchase** tab to the store app and a **wholesaler panel**, so chemists can order from the distributors they already use, receive digital invoices that update stock by themselves, and track what they owe. Later, connect customer shortages to distributor stock so a missing medicine can be "available today".

## 2. Problem

**Chemists:**
- Call or WhatsApp 3–5 distributors to fill one shortage list.
- Type every purchase bill in by hand (batch, expiry, rate, free quantity). This takes 30–60 minutes a day.
- Lose track of outstanding payments and credit notes.
- Expiry and breakage returns are slow and disputed.

**Distributors:**
- Orders arrive by phone, WhatsApp, salesman notes. Typing them into Marg takes time and causes errors.
- Chasing payments from hundreds of chemists.

**Us:**
- Stores that don't use our billing app give us no live stock.
- Customer orders end in "not available" when the store could have restocked the same day.

## 3. Goals and non-goals

### Goals
1. Chemists send purchase orders to their own distributors from the store app.
2. Distributor invoices arrive digitally and update the store's stock with one tap.
3. Chemists and distributors see the same ledger of bills and payments.
4. (Phase 2) Customer orders that no store can fill trigger a same-day restock.

### Non-goals
- We do **not** buy, hold or sell medicine. No warehouse, no own wholesale licence.
- No chemist-to-chemist trading.
- No lending from our own money.
- No full ERP for distributors; we sync with theirs.
- No price comparison across *all* distributors in the city in v1. Only the chemist's linked distributors.
- No Schedule X / NDPS products on the platform.

## 4. Users

| User | Who | Uses | Main need |
|---|---|---|---|
| **Store owner** | Chemist owner | Store app | Fill shortages fast, less typing, know what they owe |
| **Counter staff** | Store employee | Store app | Add items to shortage list, stock-in deliveries |
| **Distributor owner** | Wholesaler | Wholesaler panel (web + Android) | More orders, faster collections |
| **Order desk** | Distributor's billing staff | Wholesaler panel | Accept orders, push to Marg, send invoices |
| **Delivery staff** | Distributor's delivery boy | Simple link / app | Route list, mark delivered |
| **Salesman** | Distributor's field salesman | Wholesaler panel (mobile) | Take orders on behalf of chemists during visits |
| **Admin** | Our team | Admin panel | Verify licences, handle disputes, maintain blocklist |

## 5. Scope by phase

| Phase | Features | When |
|---|---|---|
| **0: Pilot** | WhatsApp shortage group (no app) | During 30-day pilot |
| **1: MVP** | Wholesaler onboarding, linking, shortage list, purchase orders, accept/part-fill, digital invoice, stock-in, ledger, UPI payment | After B2C MVP; ~2–3 months |
| **2** | Marg sync tool (distributor side), distributor stock visibility, shortage loop for customer orders, salesman mode | +2 months |
| **3** | Returns and credit notes, schemes, credit partner, analytics | Later |

## 6. Features and requirements (Phase 1 unless marked)

### 6.1 Wholesaler onboarding

| ID | Requirement |
|---|---|
| FR-1.1 | Wholesaler signs up with phone OTP, firm name, GST, address, location pin. |
| FR-1.2 | Uploads **Form 20B / 21B** licences with number and validity date, plus competent person details. |
| FR-1.3 | Account stays **Pending** until an admin verifies documents. Pending accounts can't receive orders. |
| FR-1.4 | 30, 15 and 7 days before a licence expires: reminders to the wholesaler and admin. On expiry: account **Suspended** automatically. |
| FR-1.5 | Wholesaler signs the platform agreement in-app (data rules, they are the seller, dispute process). |
| FR-1.6 | Wholesaler can add staff logins with roles: Owner, Order desk, Salesman, Delivery. |

### 6.2 Linking chemists and distributors

| ID | Requirement |
|---|---|
| FR-2.1 | A chemist can search verified wholesalers in its city and send a **link request**. |
| FR-2.2 | A wholesaler can **invite** chemists by phone number. Invite link installs the store app and pre-fills the link. |
| FR-2.3 | Link is active only when **both** accept and both licences are valid. |
| FR-2.4 | Wholesaler sets per chemist: party code (from their software), credit days, credit limit, and whether to allow orders when overdue. |
| FR-2.5 | A chemist can link any number of wholesalers. We never limit or rank links. |

**Acceptance:** an unverified or expired-licence party can never appear as linkable.

### 6.3 Product master and item mapping

Distributors and chemists name the same product differently ("DOLO 650 TAB 15S" vs "Dolo 650"). Orders and invoices fail without mapping.

| ID | Requirement |
|---|---|
| FR-3.1 | One shared **medicine master** (same as customer app) with name, company, pack, composition, HSN, schedule tag. |
| FR-3.2 | Each wholesaler's item list is mapped to the master: automatic match by name + pack + company, with a review screen for uncertain matches. |
| FR-3.3 | Unmapped invoice lines go to the store for one-time manual matching; the choice is remembered. |
| FR-3.4 | Items tagged `BLOCKED_LAW` or `B2B_BLOCKED` (Schedule X, NDPS) can't be ordered or invoiced. |

### 6.4 Shortage list (store app)

| ID | Requirement |
|---|---|
| FR-4.1 | Items are added automatically when stock falls below the item's **reorder level** (set by store, or suggested from the last 30 days of sales). |
| FR-4.2 | Counter staff can add items by search or barcode scan, with a note ("customer asked"). |
| FR-4.3 | (Phase 2) Customer orders that failed for this store add the item automatically. |
| FR-4.4 | Each item shows current stock, last purchase rate, last distributor, and suggested quantity. |

### 6.5 Purchase orders

| ID | Requirement |
|---|---|
| FR-5.1 | Store creates an order from the shortage list or by search. |
| FR-5.2 | Store picks a distributor per item, or one distributor for all. The app defaults each item to the last distributor it was bought from. |
| FR-5.3 | One order is split automatically into **one purchase order per distributor**. |
| FR-5.4 | Before sending: licence check (both sides), blocklist check, credit check (warn if over limit or overdue; block only if the wholesaler chose that). |
| FR-5.5 | Store can mark an order **Urgent** (today). |
| FR-5.6 | Store can cancel until the wholesaler accepts. |
| FR-5.7 | Orders work offline: saved on the phone and sent when the network returns. |

### 6.6 Order handling (wholesaler panel)

| ID | Requirement |
|---|---|
| FR-6.1 | New order alert: push + sound. Urgent orders shown on top. |
| FR-6.2 | Per line: accept full, accept part (enter quantity), mark short, or offer a **substitute** (same composition and strength, different brand). |
| FR-6.3 | Substitutes need the store's approval before invoicing. |
| FR-6.4 | Store is told the result within the app; short items go back to its shortage list. |
| FR-6.5 | Phase 1 without sync: order desk can export the order (CSV / print) to type into their software, or bill in our light billing screen. |
| FR-6.6 | (Phase 2) Sync tool pushes accepted orders straight into Marg as sales orders. |

### 6.7 Digital invoice and stock-in

| ID | Requirement |
|---|---|
| FR-7.1 | Invoice arrives in the store app with: both licence numbers, GSTINs, invoice no. and date, and per line: item, batch, expiry, MRP, rate, free qty, discount, GST. |
| FR-7.2 | Sources: synced from distributor software (Phase 2), our light billing screen, or upload of the distributor's invoice file/PDF with line extraction. |
| FR-7.3 | On delivery the store checks goods and taps **Stock in**. Each line can be marked received, short, or damaged. |
| FR-7.4 | Stock-in adds batch, expiry and quantity to the store's stock and records the purchase for GST. |
| FR-7.5 | Short or damaged lines raise a **dispute** to the wholesaler. |
| FR-7.6 | Expiry under 3 months on any line shows a warning before stock-in. |

**Acceptance:** stock-in of a 30-line invoice takes under 1 minute when all lines are mapped.

### 6.8 Ledger and payments

| ID | Requirement |
|---|---|
| FR-8.1 | Per chemist–distributor pair: invoices, payments, credit notes, running balance, overdue days. Both sides see the same ledger. |
| FR-8.2 | Store can pay one or several invoices by UPI (Razorpay). Money goes to the wholesaler's account, not ours. |
| FR-8.3 | Payments made outside the app (cash, cheque, bank transfer) can be recorded by the wholesaler; the store confirms. |
| FR-8.4 | Wholesaler can send payment reminders (in-app + WhatsApp) for overdue bills. |

### 6.9 Shortage loop (Phase 2)

| ID | Requirement |
|---|---|
| FR-9.1 | When customer-order matching finds no store with the item ([12](../12_APP_FLOWS.md) section 3), the app asks the nearest 3 stores: "Can you get this today?" |
| FR-9.2 | A store that taps Yes sends an Urgent order to its distributor automatically. |
| FR-9.3 | If the distributor accepts with a delivery time, the customer sees "Available by [time] today" and can order with payment held. |
| FR-9.4 | If the distributor doesn't respond in 15 minutes, the customer sees "Not available. Notify me". |
| FR-9.5 | Prescription rules don't change: pharmacist approval still happens before payment capture. |

### 6.10 Returns and schemes (Phase 3)

- Store raises expiry/breakage return requests with batch and quantity; wholesaler approves; credit note appears in the ledger.
- Wholesaler creates schemes (e.g. 10+1 free) visible only to its linked chemists.

### 6.11 Admin panel additions

- Wholesaler verification queue, licence expiry dashboard, suspend/unsuspend.
- B2B blocklist management (shared with [09](../09_BLOCKED_MEDICINES.md) tags).
- Disputes: short supply, wrong batch, damage, payment mismatch.
- Item mapping review for low-confidence matches.
- Reports: B2B orders per day, fill rate, invoice-to-stock-in time.

## 7. Business rules

| Rule | Detail |
|---|---|
| **Licences** | Both parties must hold valid licences at the moment an order is sent *and* when it's invoiced. |
| **Blocklist** | Schedule X and NDPS products are never orderable or invoiceable in B2B. |
| **No chemist-to-chemist** | Only verified wholesalers can be sellers. |
| **Neutral platform** | No exclusive areas, no ranking of distributors, no fixed margins. Prices are set by the wholesaler. |
| **Data visibility** | A wholesaler sees only orders sent to it and the shared ledger. Never the store's sales, stock, customers or other suppliers. Wholesalers never see each other's data. |
| **Money** | B2B payments go straight to the wholesaler. We never hold B2B funds. |

### Timers (starting values; tune in pilot)

| Step | Timeout | Then |
|---|---|---|
| Wholesaler accepts (normal) | 2 working hours | Reminder; store can resend to another distributor |
| Wholesaler accepts (urgent) | 15 min | Store prompted to try another distributor |
| Store approves substitute | 30 min | Line marked short |
| Stock-in after delivery | 24 hours | Reminder to store |
| Dispute response | 48 hours | Escalate to admin |

## 8. Order states

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Sent: licence + blocklist + credit checks OK
    Sent --> Cancelled: store cancels before accept
    Sent --> Accepted
    Sent --> Rejected
    Accepted --> AwaitingSubstituteOK: substitute offered
    AwaitingSubstituteOK --> Accepted: store approves or line dropped
    Accepted --> Invoiced
    Invoiced --> Dispatched
    Dispatched --> Received
    Received --> StockedIn
    Received --> Disputed: short / damaged / wrong batch
    Disputed --> StockedIn: credit note or replacement
    StockedIn --> Paid
    Rejected --> [*]
    Cancelled --> [*]
    Paid --> [*]
```

## 9. Data model (key entities)

| Entity | Key fields |
|---|---|
| `Wholesaler` | id, firm name, GSTIN, licence_20B, licence_21B, validity dates, competent person, status (Pending / Active / Suspended), location |
| `WholesalerUser` | id, wholesaler_id, phone, role (Owner / OrderDesk / Salesman / Delivery) |
| `StoreWholesalerLink` | store_id, wholesaler_id, party_code, credit_days, credit_limit, block_if_overdue, status |
| `Medicine` | id, name, company, pack, composition, strength, HSN, tag (`OTC` / `H` / `H1` / `STRICT` / `BLOCKED_LAW` / `BLOCKED_POLICY` / `B2B_BLOCKED`) |
| `WholesalerItemMap` | wholesaler_id, their_item_code, their_item_name, medicine_id, match_confidence |
| `ShortageItem` | store_id, medicine_id, source (auto / manual / customer), suggested_qty, note |
| `PurchaseOrder` | id, store_id, wholesaler_id, status, urgent, created_at, parent_order_id (for splits) |
| `PurchaseOrderLine` | po_id, medicine_id, qty_ordered, qty_accepted, substitute_medicine_id, line_status |
| `PurchaseInvoice` | id, po_id, invoice_no, date, totals, source (sync / light billing / upload) |
| `PurchaseInvoiceLine` | invoice_id, medicine_id, batch, expiry, MRP, rate, free_qty, discount, GST, qty_received, qty_damaged |
| `LedgerEntry` | store_id, wholesaler_id, type (invoice / payment / credit note), amount, ref_id, date |
| `Dispute` | id, invoice_id, lines, reason, status, resolution |

## 10. Non-functional requirements

| Area | Requirement |
|---|---|
| **Devices** | Store and wholesaler apps run on low-end Android phones (2 GB RAM). Wholesaler panel also on web. |
| **Offline** | Shortage list, order creation and stock-in work offline and sync later. |
| **Language** | English and Hindi at launch; add regional languages per city. |
| **Speed** | Order send → wholesaler alert under 5 seconds. Search results under 1 second. |
| **Security** | Role-based access; every action logged (who, what, when). Licence documents stored encrypted. |
| **Privacy** | DPDP Act 2023: consent, purpose limit, breach plan. Data rules from §7 enforced in the backend, not just the UI. |
| **Audit** | Purchase invoices and licence checks kept for at least the period the Drugs Rules and GST law require (confirm with lawyer). |
| **Uptime** | 99.5% during 8 AM – 11 PM. |

## 11. Integrations

| Integration | Phase | Purpose |
|---|---|---|
| **Marg ERP sync tool** (distributor side) | 2 | Push orders in, pull invoices and stock out |
| Other ERPs (GoFrugal, etc.) | 3 | Same, based on which ones the pilot city uses |
| **Razorpay / UPI** | 1 | B2B payments straight to the wholesaler |
| **WhatsApp Business API** | 1 | Order alerts, payment reminders |
| **GST e-invoice (IRN)** | 2 | Larger distributors must issue e-invoices; read the IRN and QR from synced invoices (check the current turnover threshold) |
| Credit partner | 3 | Referral for chemist credit lines |

## 12. Success metrics

| Metric | Target at 3 months after Phase 1 launch (one city) |
|---|---|
| Active wholesalers | 10+ |
| Active stores ordering weekly | 50+ |
| B2B orders per day | 100+ |
| Fill rate (accepted qty ÷ ordered qty) | 85%+ |
| Invoices stocked in digitally | 70%+ of B2B invoices |
| Time from delivery to stock-in | Median under 2 hours |
| Stores also using our billing app | 60%+ of B2B stores |
| (Phase 2) Customer shortages turned into same-day orders | 20%+ |

## 13. Release plan

| Milestone | Contents | Exit criteria |
|---|---|---|
| **M0: Pilot** | WhatsApp shortage group | Go signals in [01_B2B_PLAN.md](01_B2B_PLAN.md) test table |
| **M1: Alpha** (3 distributors, 10 stores) | Onboarding, linking, orders, light billing, stock-in | 20 real orders stocked in without help |
| **M2: Beta** (5–10 distributors, 50 stores) | Ledger, UPI payments, item mapping review | Metrics trending to targets in §12 |
| **M3: Phase 2** | Marg sync, stock visibility, shortage loop, salesman mode | One Marg distributor live with no manual typing |

## 14. Risks

| Risk | Mitigation |
|---|---|
| Distributors won't change how they take orders | Sync with Marg so nothing changes in their software; start with order desk export |
| Item mapping errors cause wrong stock | Confidence threshold; store confirms new matches; remember choices |
| Trade body opposition | Stay neutral, no discounts, no own stock; position as software for existing relationships |
| Pharmarack / Retailio already in the city | Our pull is the billing app + customer orders, which they don't have |
| Data fears | Written data promise; backend-enforced visibility rules |
| Licence fraud | Admin document check; expiry auto-suspend; spot checks with state drug controller records where available |

## 15. Open questions

- [ ] Lawyer: wholesaler agreement, chemist-to-chemist rule, record-keeping periods.
- [ ] Which ERPs do pilot-city distributors use? (Decides sync tool order.)
- [ ] Wholesaler pricing: flat monthly or % of orders?
- [ ] Is invoice PDF extraction accurate enough for Phase 1, or wait for sync?
- [ ] Do salesmen want to place orders for chemists in the app, or will they resist?
