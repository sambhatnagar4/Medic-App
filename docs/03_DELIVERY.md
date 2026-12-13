# 3. Delivery without our own logistics

## About Rapido

Our original idea was that Rapido riders get a notification when an order is placed, pick it up from the store and deliver it.

**Problem:** we can't send alerts to Rapido's riders ourselves. Their app belongs to Rapido. This only works with a **business partnership** and API access from Rapido.

**Plan:** pitch Rapido as a partner, but don't depend on it.

## Recommended setup (in priority order)

| Priority | Option | Why |
|---|---|---|
| 1 | **The store's own delivery boy** | Most local chemists already deliver nearby. Pay them a small fee per order. |
| 2 | **Delivery companies with APIs** (Shadowfax, Porter, Borzo) | Our app books a rider automatically when the store marks the order "packed". |
| 3 | **ONDC logistics** | One connection to India's open commerce network gives access to many delivery companies. Check that medicines are allowed in the category for each city. |
| 4 | **Rapido** | Only if a B2B deal and API access are agreed. |

## Rules for any rider

- **Sealed, tamper-proof bag**, packed and sealed by the store.
- **OTP on handover** to the customer.
- **Cold box** for items like insulin and some vaccines.
- The rider never opens or checks the medicines; dispensing is done by the store's pharmacist.

## Order flow

1. User places the order and pays (prescription approved if needed).
2. Store accepts and packs it.
3. If the store has its own rider, the store delivers. If not, our system books a rider through a delivery API.
4. Live tracking for the user.
5. OTP handover, and the order is closed.
