# Order Management – User Flows

## 1. Scenario: Standard Fulfillment (Pick & Pack)
**Actor**: Vendor
**Pre-condition**: New order #123-A received (Paid).

### Flowchart
```mermaid
graph TD
    A[New Order Email] --> B[Log into Dashboard]
    B --> C[View 'Awaiting Shipment']
    C --> D[Print Packing Slip]
    D --> E[Pack Box]
    E --> F[Hand to Carrier]
    F --> G[Click 'Mark Shipped']
    G --> H[Enter Tracking Info]
    H --> I[Status: SHIPPED]
    I --> J[User Notified]
```

1.  **Notification**: Vendor gets email "New Order #123-A".
2.  **Action**: Logs in, goes to "Orders".
3.  **Process**:
    *   Vendor prints Packing Slip.
    *   Picks "The Hobbit" from shelf.
    *   Packs box.
4.  **Update**:
    *   Vendor clicks "Fulfill".
    *   Selects Carrier: "FedEx".
    *   Enters Tracking: "123456789".
5.  **Result**: Order moves to "Completed History".

## 2. Scenario: Cancelling an Order (Out of Stock)
**Actor**: Vendor
**Context**: Inventory count was wrong; cannot fulfill item.

### Flowchart
```mermaid
graph TD
    A[Start Fulfillment] --> B{Item Missing?}
    B -- Yes --> C[Click Cancel Order]
    C --> D[Select Reason: OOS]
    D --> E[Confirm Penalty Warning]
    E --> F[Status: CANCELLED]
    F --> G[Auto-Refund User]
    G --> H[Update Inventory to 0]
```

1.  **Discovery**: Vendor creates to pick item, realizes shelf is empty.
2.  **Action**: Opens Order #123-A.
3.  **Decision**: Clicks "Cancel Order".
4.  **Context**: System warns "This will affect your Seller Rating."
5.  **Confirm**: Vendor proceeds.
6.  **Result**: User refunded immediately.

## 3. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **Invalid Tracking** | basic regex validation checks if tracking number matches carrier format. |
| **User Cancel Request** | If User requests cancel while state is `Awaiting`, Vendor sees a flag "User Requested Cancel". Vendor can Approve (easy) or Reject (if already shipped). |
