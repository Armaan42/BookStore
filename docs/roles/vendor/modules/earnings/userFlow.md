# Earnings – User Flows

## 1. Scenario: Withdrawing Funds
**Actor**: Vendor
**Pre-condition**: Available Balance > $0.

### Flowchart
```mermaid
graph TD
    A[View Wallet] --> B{Balance > Min?}
    B -- Yes --> C[Click Withdraw]
    C --> D[Confirm Bank Account]
    D --> E[System Fraud Check]
    E -- Pass --> F[Initiate Transfer]
    F --> G[Balance: $0]
    G --> H[Email: Payout on the way]
```

1.  **Access**: Vendor goes to "Earnings".
2.  **Review**:
    *   Available: $1,250.00.
    *   Pending: $400.00.
3.  **Action**: Clicks "Withdraw All".
4.  **Confirm**: System indicates "Funds will arrive in 2-3 business days".
5.  **Result**: Available balance resets to $0.00. Payout record created.

## 2. Scenario: Viewing Transaction History
**Actor**: Vendor
**Goal**: Understand why a specific payout was lower than expected.

### Flowchart
```mermaid
graph TD
    A[History Tab] --> B[Filter by Date]
    B --> C[Expand Month View]
    C --> D[See Line Items]
    D --> E[Click Order #123]
    E --> F[Show Breakdown]
    F --> G[Item: $20, Fee: -$2]
```

1.  **Drill-down**: Vendor clicks on "Payout #99".
2.  **Breakdown**: System lists all Orders included in that payout.
3.  **Detail**: Vendor sees "Order #55 Refunded" listed as a debit, explaining the difference.

## 3. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **Bank Failure** | If the bank rejects the transfer (invalid routing #), the system reverses the Payout. Funds return to "Available Balance" and Vendor is emailed "Payout Failed". |
| **Split Split Payout** | If vendor uses multiple currencies (unlikely for MVP), system separates wallets per currency. |
