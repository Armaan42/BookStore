# Cart & Checkout – User Flows

## 1. Scenario: Multi-Vendor Checkout
**Actor**: Customer
**Context**: Cart contains: Item A (Vendor 1, $10) and Item B (Vendor 2, $20).

### Flowchart
```mermaid
graph TD
    A[View Cart] --> B[Click Checkout]
    B --> C[Enter Address]
    C --> D[Calc Shipping]
    D --> E[Show Total: $30 + $5(V1) + $5(V2)]
    E --> F[Enter Card Details]
    F --> G[Click Pay]
    G --> H[System Splits Order]
    H --> I[Order #101 (V1) & Order #102 (V2)]
    I --> J[Success Page]
```

1.  **Review**: User sees the cart split visually: "Package 1 from NY, Package 2 from CA".
2.  **Shipping**: User selects "Standard" for Package 1 and "Express" for Package 2.
3.  **Payment**: User enters card once. Total charge is $40.
4.  **Processing**:
    *   System validates stock for both.
    *   System creates 2 separate database records.
    *   System sends 2 separate "New Order" emails to Vendors.
    *   System sends 1 "Order Confirmation" email to User.

## 2. Scenario: Payment Failure
**Actor**: Customer
**Context**: Insufficient funds.

### Flowchart
```mermaid
graph TD
    A[Processing...] --> B{Gateway Response}
    B -- Declined --> C[Show Error Message]
    C --> D[Keep Cart Intact]
    D --> E[User Retries New Card]
```

1.  **Attempt**: User clicks Pay.
2.  **Fail**: Spinner stops, Red text appears: "Your bank declined this transaction."
3.  **Recovery**: User does not lose the items in cart. Can click "Edit Payment" to try another card.

## 3. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **Stockout during Checkout** | If Item A goes out of stock *while* user is typing address, the final "Pay" click fails with "Item A is no longer available". Cart refreshes to remove Item A. |
| **Session Timeout** | If user idles for 30 mins on Checkout, redirect to Cart to re-validate prices and stock. |
