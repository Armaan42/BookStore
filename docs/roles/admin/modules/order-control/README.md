# Order Control Module

## 1. Module Purpose
The **Order Control Module** gives Admins global visibility and intervention capabilities over all transactions on the platform. It is the "Command Center" for customer service and dispute resolution.

### Why This Module Exists
While Vendors fulfill orders, they may fail to do so, or products may be lost/damaged. The Admin needs a higher-level authority to override Vendor actions, force refunds, or track platform-wide GMV (Gross Merchandise Value).

## 2. Scope & Responsibilities
*   **Global Tracking**: Searchable view of every order placed by any user to any vendor.
*   **Dispute Resolution**: Mediation interface for "Item Not Received" or "Damaged" claims.
*   **Financial Override**: Ability to manually refund a customer (deducting from Vendor balance) or process platform credits.

## 3. Key Features
1.  **Master Order Search**: Filter by Order ID, Customer Email, Vendor Name, or Status (`Disputed`, `Failed`).
2.  **Conversation Log**: Read-only view of messages between Customer and Vendor.
3.  **Force Refund**: A tool to bypass the Vendor's approval for a refund in clear-cut cases.
4.  **Transaction Trail**: Detailed log of payment gateway events (Auth, Capture, Refund).

## 4. Conceptual Data Entities
*   **MasterOrder**: The parent record (Customer pays $50).
*   **SubOrder**: The child record (Vendor A gets $20, Vendor B gets $30).
*   **DisputeTicket**: A claim raised against a SubOrder.
*   **RefundTransaction**: Evidence of money returned.

## 5. Dependencies
*   **Payment Gateway (Stripe)**: For processing actual refunds.
*   **Vendor Order Management**: The source of status updates.
*   **User Order History**: The customer-facing view of these records.

## 6. States
*   **Open**: Standard processing.
*   **Disputed**: Payment held, manual review required.
*   **Resolved**: Dispute closed (in favor of Customer or Vendor).

## 7. Security & Permissions
*   **Role**: `SUPPORT_AGENT` or `ADMIN`.
*   **Constraints**: Support Agents can refund up to $100; higher amounts require `SUPER_ADMIN`.
