# Order Management Module

## 1. Module Purpose
The **Order Management Module** is the operational heart of the Vendor's business. It transforms digital "Sales" into physical "Shipments".

### Why This Module Exists
To streamline the fulfillment workflow (Pick -> Pack -> Ship) and ensure customers receive tracking information promptly, which is crucial for marketplace trust.

## 2. Scope & Responsibilities
*   **Fulfillment Pipeline**: Managing orders through `Pending` -> `Processing` -> `Shipped` status.
*   **Documents**: Generating Pack Slips and Shipping Labels (optional integration).
*   **Cancellations**: Allowing vendors to cancel orders if stock is missing (with penalty).

## 3. Key Features
1.  **To-Do List**: A filtered view showing only orders that need shipping *now*.
2.  **Bulk Actions**: "Mark 5 orders as Shipped" for high-volume sellers.
3.  **Packing Slip PDF**: Auto-generated PDF containing order items and shipping address.
4.  **Courier Integration**: Input field for Carrier Name and Tracking Number.

## 4. Conceptual Data Entities
*   **VendorOrder**: The specific slice of the order belonging to this vendor.
*   **OrderItem**: The individual books in that order.
*   **Shipment**: Record of the physical package (`tracking_code`, `carrier`, `shipped_at`).

## 5. Dependencies
*   **User Cart**: Creates the order.
*   **Earnings Module**: Completion of an order releases funds to the Wallet.
*   **Email Service**: Sends "Your Order Has Shipped" to the User.

## 6. States
*   **Awaiting Fulfillment**: User paid, Vendor needs to act.
*   **Shipped**: Package handed to carrier.
*   **Delivered**: Carrier confirms arrival.
*   **Cancelled**: Vendor or User cancelled before shipment.

## 7. Security & Permissions
*   **Role**: `VENDOR_STAFF`.
*   **Constraints**: Cannot see the User's full credit card info (only last 4 digits if needed).
