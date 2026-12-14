# CS-096 — Seller Marketplace Data Flows

## Seller onboarding and listing

```mermaid
sequenceDiagram
    participant S as Seller
    participant ON as Onboarding
    participant K as KYC/Bank
    participant O as Offer/Catalog
    participant M as Moderation
    S->>ON: Register seller
    ON->>K: KYC/tax/bank
    K-->>ON: Approved/hold/reject
    S->>O: Create listing/offer
    O->>M: Moderation/risk
    M-->>O: Approved/rejected
```

## Split checkout

```mermaid
sequenceDiagram
    participant B as Buyer
    participant O as Parent Order
    participant I as Inventory
    participant P as Payment
    participant SO as Seller Suborders
    B->>O: Multi-seller checkout
    O->>I: Reserve each seller/SKU
    O->>P: Split authorization/capture
    P-->>SO: Seller allocations
    SO-->>B: Split order state
```

## Payout ledger

```mermaid
flowchart TD
    A[Delivered/suborder] --> B[Commission/fee/tax]
    B --> C[Refund/return adjustments]
    C --> D[Seller payout ledger]
    D --> E[Payout batch/bank]
    E --> F[Reconciliation]
```
