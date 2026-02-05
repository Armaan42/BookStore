# User Orders Module

## 1. Module Purpose
The **Orders Module** allows customers to manage the post-purchase lifecycle. It is the hub for tracking packages, reviewing history, and initiating returns.

### Why This Module Exists
Transparency reduces support tickets. By letting users self-serve tracking info and returns, we reduce the load on Admin/Vendor support.

## 2. Scope & Responsibilities
*   **History**: Immutable record of past purchases.
*   **Tracking**: Real-time integration with carrier APIs.
*   **Returns**: Workflow to generate RMA (Return Merchandise Authorization) numbers.
*   **Reviews**: Triggering the ability to rate a product *only* after verified purchase.

## 3. Key Features
1.  **Timeline View**: Visual progress bar (Ordered -> Shipped -> Out for Delivery -> Delivered).
2.  **Re-Order**: "Buy it again" button.
3.  **Invoice Download**: PDF generation for receipts.
4.  **Resolution Center**: Interface to message vendor about a problem.

## 4. Conceptual Data Entities
*   **OrderSummary**: High level stats (`date`, `total`, `# items`).
*   **OrderDetails**: Drill down.
*   **ShipmentUpdate**: Event stream from carrier (`"Arrived at facility"`).

## 5. Dependencies
*   **Vendor Order Management**: Provides the updates.
*   **Review System**: Linked to delivered orders.

## 6. States
*   **Processing**: Vendor hasn't shipped yet.
*   **Shipped**: On the way.
*   **Delivered**: Completed.
*   **Returned**: Product sent back.

## 7. Security & Permissions
*   **Role**: `USER`.
*   **Constraints**: Users can only see *their own* orders. Accessing `/orders/{id}` of another user returns 403 Forbidden.
