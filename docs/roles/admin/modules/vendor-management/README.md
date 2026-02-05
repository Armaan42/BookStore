# Vendor Management Module

## 1. Module Purpose
The **Vendor Management Module** is the administrative control center for onboarding, verifying, monitoring, and regulating third-party sellers (vendors) on the platform.

### Why This Module Exists
In a multi-vendor marketplace, the platform operator (Admin) must maintain trust and safety. This module ensures that only legitimate businesses sell on the platform and provides tools to intervene when vendors violate policies or fail to fulfill orders.

## 2. Scope & Responsibilities
*   **Verification**: Validating vendor identity, business documents, and banking details.
*   **Lifecycle Management**: Handling the state transitions of a vendor account (Applied → Active → Suspended → Banned).
*   **Compliance**: Monitoring vendor performance metrics (cancellation rates, shipping delays) and enforcing platform standards.

This module **DOES NOT**:
*   Handle actual payouts (managed by *Finance Module*).
*   Manage vendor inventory content (managed by *Book Moderation Module*).

## 3. Key Features
1.  **Application Review Queue**: A workflow for reviewing pending vendor sign-ups with attached legal documents.
2.  **Vendor 360 View**: A comprehensive profile view for Admins showing vendor contact info, current status, and aggregated performance stats.
3.  **One-Click Suspension**: Ability to instantly freeze a vendor's ability to sell (hide catalog) in response to fraud or abuse.
4.  **Audit Log**: Track all administrative actions taken on a vendor account.

## 4. Conceptual Data Entities
*   **VendorProfile**: `store_name`, `legal_entity_name`, `tax_id`, `support_email`.
*   **VendorStatus**: `PENDING_APPROVAL`, `ACTIVE`, `SUSPENDED`, `REJECTED`.
*   **VerificationDocument**: Links to uploaded files (Business License, ID).
*   **AdminActionLog**: Record of who changed a vendor's status and why.

## 5. Dependencies
*   **Auth Service**: For role-based access control and user identification.
*   **Notification System**: To send emails (Welcome, Rejection, Suspension) to vendors.
*   **File Storage Service**: To retrieve and view submitted verification documents.

## 6. States
*   **Success State**: Vendor is `ACTIVE`, catalog is visible, orders are flowing.
*   **Failure State**: Vendor is `REJECTED` (cannot login/sell) or `SUSPENDED` (catalog hidden, funds frozen).

## 7. Security & Permissions
*   **Role Required**: `SUPER_ADMIN` or `VENDOR_MANAGER`.
*   **Sensitivity**: High. Access allows viewing PII (Personally Identifiable Information) and disrupting business operations.
*   **Constraints**: Admin cannot modify a Vendor's bank account details (write-protected for Vendor security).
