# 12. App flows

The full journey for every user of the system. The diagrams are Mermaid and render on GitHub.

**Four apps:**
- **Customer app** (Android first)
- **Store app**, which is also the free billing software ([08](08_STORE_INVENTORY_SOFTWARE.md))
- **Doctor**: the telemedicine partner's panel, connected through its API ([04](04_TELEMEDICINE_PARTNERS.md))
- **Admin panel** (web)

---

## 1. System overview

```mermaid
flowchart LR
    C["Customer app"] --> B["Our backend"]
    S["Store app / billing"] <--> B
    B <--> D["Telemedicine partner API"]
    B <--> L["Delivery API: Porter / Borzo / Shadowfax"]
    B <--> P["Razorpay: payment hold + split to store"]
    A["Admin panel"] --> B
    B --> N["Push / SMS / WhatsApp notifications"]
```

---

## 2. Customer: main flow

```mermaid
flowchart TD
    A["Open app"] --> B["Login with phone OTP"]
    B --> C["Detect location / pick address"]
    C --> D{"Any store open within 10 km?"}
    D -- No --> D1["Show: Opens at 8 AM. Pre-order now"]
    D -- Yes --> E["Home: search, upload prescription, categories, reorder"]
    E --> F["Search medicine"]
    F --> G{"Medicine tag"}
    G -- BLOCKED --> G1["Not shown in search; if in a prescription: Can't be sold online"]
    G -- OTC --> H["Add to cart"]
    G -- "H / H1 / STRICT" --> H
    H --> I{"Cart has prescription items?"}
    I -- No --> K["Checkout"]
    I -- Yes --> J{"Has a prescription?"}
    J -- "Yes" --> J1["Upload photo / pick a saved prescription"]
    J -- "No" --> J2["Free doctor call (see section 4)"]
    J1 --> K
    J2 --> K
    K --> L["Match a store (see section 3)"]
    L --> M["Pay: amount is HELD, not charged yet"]
    M --> N["Store accepts; pharmacist approves prescription"]
    N --> O["Payment captured; store packs and seals"]
    O --> P["Rider assigned; live tracking"]
    P --> Q["OTP handover"]
    Q --> R["Rate order; monthly medicine? set refill reminder"]
```

**Rules**
- **Emergency check:** if the search or symptoms match an emergency (chest pain, breathing trouble, high fever in a baby…), show **Call 108 / 112** at the top.
- **Payment is held** (Razorpay authorise + manual capture) until the pharmacist approves. If the prescription is rejected, the hold is released, so no refund wait.
- **ETA promise:** under 30 minutes when the store is within 3 km. If it's further away, show the real ETA honestly.

---

## 3. Store matching: who gets the order

```mermaid
flowchart TD
    A["Order ready to match"] --> B["Find stores open now within 3 km"]
    B --> C{"Live stock data?"}
    C -- "Yes: our billing app or Marg sync" --> D["Pick the nearest store that has ALL items in stock"]
    C -- "No: request and confirm" --> E["Send the request to the 3 nearest stores at once"]
    E --> F{"First store to tap Yes, I have it, within 2 min"}
    F -- Got one --> G["Order goes to that store; others get Taken"]
    F -- "No one" --> H["Expand to 5 km, then 10 km"]
    D --> G
    H --> I{"Found?"}
    I -- Yes --> G
    I -- No --> J["Tell the customer: Not available nearby. Notify me / Split order / Pre-order"]
```

**Split order (later):** if no single store has everything, offer two stores with two deliveries, or deliver only what is available now.

---

## 4. No prescription: doctor call

```mermaid
sequenceDiagram
    participant U as Customer
    participant App as Our backend
    participant Doc as Telemedicine partner
    participant S as Store
    U->>App: Needs Rx medicine, taps "Talk to a doctor (free)"
    App->>U: Pick symptoms + age + allergies
    App->>App: Emergency symptoms? then show Call 108/112 and stop
    App->>Doc: Create consult (patient info, symptoms, medicine asked)
    Doc-->>U: Doctor calls within 5-10 min
    alt Doctor agrees
        Doc-->>App: e-Prescription (doctor name, reg. no., signature)
        App->>U: Prescription added to the order
        App->>S: Order + e-prescription
    else Doctor suggests something else
        Doc-->>App: e-Prescription with a different medicine, or advice only
        App->>U: Cart updated / order cancelled, nothing charged
    end
```

- The doctor is paid **per consult, never per approval**.
- Blocked medicines **cannot** be prescribed through the doctor panel.

---

## 5. Store app flow

```mermaid
flowchart TD
    A["New order alert: loud sound + push"] --> B{"Accept within 2 min?"}
    B -- No / Reject --> B1["Order goes to the next store"]
    B -- Accept --> C{"Prescription items?"}
    C -- No --> E["Pack"]
    C -- Yes --> D{"Pharmacist checks prescription"}
    D -- Reject --> D1["Pick a reason: unclear, expired, wrong drug, blocked; customer is told, hold released"]
    D -- Approve --> D2["Record quantity against prescription; H1 register entry auto-filled"]
    D2 --> E
    E --> F["Scan items: batch + expiry auto-recorded, stock reduced"]
    F --> G["GST bill auto-generated in the store's name"]
    G --> H["Seal bag, tap Packed"]
    H --> I{"Store has its own delivery boy free?"}
    I -- Yes --> J["Assign own delivery boy"]
    I -- No --> K["We book a delivery partner rider"]
    J --> L["Handover; customer OTP closes the order"]
    K --> L
    L --> M["Payout: order money minus commission, settled T+1"]
```

**Store app also has:** billing for walk-in customers, stock and purchase entry (photo of the distributor bill), expiry alerts, a shop open/closed toggle with hours, and an earnings report.

---

## 6. Delivery flow

```mermaid
flowchart TD
    A["Store taps Packed"] --> B{"Own delivery boy?"}
    B -- Yes --> C["Delivery boy app / link: pickup, navigate, OTP"]
    B -- No --> D["Book rider via delivery API"]
    D --> E{"Rider assigned within 5 min?"}
    E -- No --> F["Try the second delivery company"]
    F --> G{"Assigned?"}
    G -- No --> H["Alert ops; call the store and customer; offer a new ETA or cancel"]
    E -- Yes --> I["Rider reaches store; store checks the rider's code"]
    G -- Yes --> I
    C --> J["Live tracking for customer"]
    I --> J
    J --> K["Customer gives OTP; delivered"]
    K --> L{"Cold-chain item?"}
    L -- Yes --> L1["Must be delivered in a cold box: checked at pickup"]
```

---

## 7. Order states

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> AwaitingDoctor: Rx needed, no prescription
    AwaitingDoctor --> Created: e-prescription received
    AwaitingDoctor --> Cancelled: doctor declines
    Created --> PaymentHeld
    PaymentHeld --> Matching
    Matching --> StoreAccepted
    Matching --> NotAvailable: no store found
    StoreAccepted --> RxApproved: pharmacist approves (or no Rx needed)
    StoreAccepted --> RxRejected
    RxRejected --> Cancelled: hold released
    RxApproved --> Packed: payment captured
    Packed --> RiderAssigned
    RiderAssigned --> PickedUp
    PickedUp --> Delivered: OTP matched
    PickedUp --> Failed: customer not reachable
    Failed --> ReturnedToStore
    NotAvailable --> [*]
    Cancelled --> [*]
    Delivered --> [*]
    ReturnedToStore --> [*]
```

---

## 8. Store onboarding (ground work)

```mermaid
flowchart TD
    A["Visit store"] --> B["Explain: more orders, free billing app, 5-8% commission"]
    B --> C["Collect: drug licence, pharmacist registration, GST, bank details, photos"]
    C --> D["Sign store agreement: they dispense + check Rx; data belongs to them"]
    D --> E["Admin verifies documents"]
    E --> F{"Current software?"}
    F -- "None / paper" --> G["Install our billing app; load stock"]
    F -- "Marg / other" --> H["Install sync tool"]
    F -- "Won't do either" --> I["Request-and-confirm mode"]
    G --> J["Set hours, delivery boy yes/no, location pin"]
    H --> J
    I --> J
    J --> K["Test order; go live; QR poster at the counter"]
```

---

## 9. Admin panel

- **Stores:** verify licences, approve/suspend, set commission, see ratings.
- **Medicine master:** tags (`OTC`, `H`, `H1`, `STRICT`, `BLOCKED_LAW`, `BLOCKED_POLICY`), monthly update for new government bans ([09](09_BLOCKED_MEDICINES.md)).
- **Orders:** live map, stuck orders (no store / no rider), cancellations, refunds.
- **Prescriptions:** audit trail, flag repeat or suspicious orders.
- **Doctors:** consult count, approval rate, average wait time.
- **Payouts:** store settlements, commission reports.
- **Support:** customer and store tickets, grievance officer log.

---

## 10. Customer app screens (MVP)

1. Login (OTP)
2. Location / address
3. Home (search, upload prescription, open-now stores, reorder)
4. Search results (tags: No Rx needed / Rx needed)
5. Medicine detail (price, MRP, generic alternatives)
6. Cart
7. Prescription: upload / saved / talk to doctor
8. Doctor call waiting screen
9. Checkout + payment
10. Order tracking (status + live rider)
11. Order history + reorder
12. Saved prescriptions + refill reminders
13. Profile, addresses, help

## Timers (starting values; tune in the pilot)

| Step | Timeout | Then |
|---|---|---|
| Store accepts | 2 min | Next store |
| Pharmacist checks Rx | 5 min | Escalate to admin / next store |
| Packing | 5 min | Reminder to store |
| Rider assigned | 5 min | Second delivery company |
| Doctor calls back | 10 min | Show the wait; offer to cancel |
