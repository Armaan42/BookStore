# Cart & Checkout Module

## 1. Module Purpose
The **Cart & Checkout Module** is the transactional engine. It handles specific complexity of multi-vendor baskets: splitting payments, calculating aggregate shipping, and securing financial data.

### Why This Module Exists
To provide a unified checkout experience (One "Complete Order" button) even when the user is technically buying 5 items from 5 different companies in different states.

## 2. Scope & Responsibilities
*   **Persist Cart**: Saving items across sessions (Guest -> Logged In merge).
*   **Order Splitting**: Logic to decompose a single cart into multiple Vendor Sub-Orders.
*   **Tax Calculation**: Determining sales tax based on *each* vendor's nexus and the customer's destination.
*   **Payment**: Tokenization and capture via Stripe/PayPal.

## 3. Key Features
1.  **Grouped Cart View**: Visualizing items grouped by "Shipment 1 (Vendor A)", "Shipment 2 (Vendor B)".
2.  **Address Validation**: API check (e.g., USPS/Google Maps) to ensure deliverability.
3.  **Promo Codes**: Logic to apply coupons globally (Platform wide) or specific to one Vendor.
4.  **Guest Checkout**: Flow allowing purchase without permanent account creation.

## 4. Conceptual Data Entities
*   **CartSession**: Temporary storage (`expires_at`).
*   **CheckoutIntent**: The payment secret from the gateway.
*   **ShippingRate**: Calculated cost per vendor shipment.

## 5. Dependencies
*   **Inventory Service**: Final stock check before payment capture.
*   **Payment Gateway**: The acquirer.
*   **Tax Service (Avalara/Stripe Tax)**: Real-time calculation.

## 6. States
*   **Active**: Cart has items.
*   **Locked**: Payment processing in progress (Inventory reserved).
*   **Converted**: Order placed (Cart emptied).
*   **Abandoned**: User left site.

## 7. Security & Permissions
*   **Role**: `GUEST` or `USER`.
*   **Security**: PCI-DSS compliance (No raw card data touches our server). CSRF protection on checkout forms.
