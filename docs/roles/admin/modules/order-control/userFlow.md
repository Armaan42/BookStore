# Order Control – User Flows

## 1. Scenario: Intervening in a "Non-Delivery" Dispute
**Actor**: Support Agent
**Context**: Customer claims order #123 never arrived; Vendor says "It was delivered".

### Flowchart
```mermaid
graph TD
    A[Dispute Alert] --> B[Open Order Details]
    B --> C[Review Tracking Info]
    C --> D{Tracking Valid?}
    D -- No --> E[Force Refund to Customer]
    E --> F[Strike against Vendor]
    D -- Yes --> G[Check Destination]
    G --> H{Delivered to Correct Address?}
    H -- Yes --> I[Close Dispute (Favor Vendor)]
    H -- No --> E
```

1.  **Alert**: Admin dashboard highlights "Dispute #99: Order #123".
2.  **Investigation**:
    *   Admin clicks tracking link provided by Vendor.
    *   Carrier site says "Label Created" (not picked up) for 10 days.
3.  **Ruling**: Admin decides Vendor is at fault.
4.  **Action**: Clicks "Resolve: Full Refund".
5.  **Execution**:
    *   Stripe processes refund to Customer.
    *   Vendor's pending balance is debited.
    *   Vendor receives "Dispute Lost" notification.

## 2. Scenario: Viewing Global Sales Stats
**Actor**: Business Analyst / Admin
**Goal**: Check platform health during Black Friday.

### Flowchart
```mermaid
graph TD
    A[Dashboard] --> B[Filter Date: Today]
    B --> C[Aggregated View]
    C --> D[Graph: Orders / Hour]
    C --> E[List: Top Vendors]
```

1.  **Access**: Admin navigates to "Order Analytics".
2.  **Filter**: Sets date range to "Last 24 Hours".
3.  **Review**:
    *   Total GMV: $50,000.
    *   Total Orders: 2,500.
    *   Failed Payments: 15 (0.6%).

## 3. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **Vendor Balance < Refund** | If Admin forces a refund but Vendor has $0 balance, the system processes the refund from the **Platform Reserve** and puts the Vendor balance into negative (debt). |
| **Chargeback** | If a customer files a credit card chargeback, the system automatically locks the Order and freezes related Vendor funds until resolved. |
