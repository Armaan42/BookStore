# Earnings & Payouts Module

## 1. Module Purpose
The **Earnings Module** provides financial transparency and liquidity to vendors. It converts "Shipped Orders" into "Withdrawable Cash" after deducting platform commissions.

### Why This Module Exists
To automate the complex accounting of multi-vendor marketplaces (splitting payments, holding funds in escrow, handling refunds) and provide vendors with trust in the financial system.

## 2. Scope & Responsibilities
*   **ledger**: Tracking every credit (sale) and debit (commission, refund).
*   **Payouts**: Interface to request transfer to a bank account.
*   **Tax Documents**: Generating monthly invoices for platform fees.

## 3. Key Features
1.  **Net Revenue Calculation**: `(Item Price + Shipping) - (Platform Commission + Payment Fee) = Net Earning`.
2.  **Hold Period**: Automatic "Escrow" system where funds are `Pending` for X days (e.g., 7 days) after delivery to cover potential returns.
3.  **Bank Setup**: Integration with Stripe Connect or similar for compliance (KYC).

## 4. Conceptual Data Entities
*   **Wallet**: The Vendor's balance (`available`, `pending`).
*   **Transaction**: A single line item (`type: SALE`, `amount: +$15.00`).
*   **Payout**: A transfer event (`amount: $500`, `status: PROCESSING`, `destination_bank: ****1234`).

## 5. Dependencies
*   **Order Module**: Triggers the initial credit.
*   **Vendor Management**: KYC status determines if payouts are allowed.

## 6. States
*   **Pending**: Funds held (Order just shipped).
*   **Available**: Funds ready to withdraw (Hold period passed).
*   **In_Transit**: Payout initiated/processing.
*   **Paid**: Money reached bank.

## 7. Security & Permissions
*   **Role**: `VENDOR_ADMIN` (Staff cannot view financials).
*   **Security**: Bank details are tokenized/masked. MFA required to change payout settings.
