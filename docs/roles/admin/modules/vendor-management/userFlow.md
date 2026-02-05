# Vendor Management – User Flows

## 1. Scenario: Reviewing & Approving a New Vendor
**Actor**: Admin (Vendor Manager)
**Pre-condition**: Vendor has completed registration; Status is `PENDING_APPROVAL`.

### Flowchart
```mermaid
graph TD
    A[Admin Logs In] --> B[Opens Vendor Requests]
    B --> C{Select Request}
    C --> D[Review Documents]
    D --> E{Valid?}
    E -- Yes --> F[Approve Application]
    E -- No --> G[Reject Application]
    F --> H[Update Status: ACTIVE]
    H --> I[Send Welcome Email]
```

1.  **Navigate**: Admin logs in and clicks "Vendor Requests" in the sidebar.
2.  **Select**: System displays a list of pending applications. Admin clicks "Details" on a specific request.
3.  **Review**:
    *   Admin views "Store Name", "Business Address", and "Tax ID".
    *   Admin opens "Uploaded Documents" (PDF viewer/Image modal).
4.  **Decision (Approve)**:
    *   Admin clicks "Approve Application".
    *   System prompts for confirmation.
5.  **Execution**:
    *   System updates Vendor status to `ACTIVE`.
    *   System triggers "Welcome" email to Vendor.
    *   System logs the action: `Admin {ID} approved Vendor {ID}`.

## 2. Scenario: Rejecting a Vendor Application
**Actor**: Admin
**Pre-condition**: Vendor application contains invalid or blurry documents.

### Flowchart
```mermaid
graph TD
    A[Admin Reviews App] --> B{Decision?}
    B -- Reject --> C[Input Rejection Reason]
    C --> D[Submit Form]
    D --> E[Update Status: REJECTED]
    E --> F[Notify Vendor]
    F --> G[Vendor Re-submits]
    G --> A
```

1.  **Navigate**: Admin views "Vendor Application Details".
2.  **Decision (Reject)**:
    *   Admin clicks "Reject".
    *   **Input**: System requires a "Rejection Reason" (Dropdown: "Invalid Docs", "Fraud Risk", "Other") and an optional text note.
3.  **Execution**:
    *   Admin submits form.
    *   System updates status to `REJECTED`.
    *   System sends email to Vendor with the specific Rejection Reason.
    *   Vendor is allowed to re-submit documents (state transitions back to `PENDING` upon re-submission).

## 3. Scenario: Emergency Suspension (Fraud Detected)
**Actor**: Super Admin
**Context**: A vendor is suspected of listing fake books or not shipping orders.

### Flowchart
```mermaid
graph TD
    A[Suspicion Flagged] --> B[Search Vendor]
    B --> C[Open Vendor 360]
    C --> D[Click Suspend Store]
    D --> E[Select Reason: Fraud]
    E --> F{Confirm High Risk?}
    F -- Yes --> G[Status: SUSPENDED]
    G --> H[Hide Inventory]
    G --> I[Freeze Payouts]
```

1.  **Search**: Admin searches for vendor by name or ID in "All Vendors" view.
2.  **Access**: Admin opens "Vendor 360" profile.
3.  **Action**: Admin clicks "Suspend Store".
4.  **Configuration**:
    *   Admin selects reason: "Fraud Investigation".
    *   Admin toggles "Hide Inventory" (True).
    *   Admin toggles "Freeze Payouts" (True).
5.  **Confirm**: Admin enters password or 2FA to confirm (High-risk action).
6.  **Result**:
    *   Vendor status becomes `SUSPENDED`.
    *   All vendor's products are immediately removed from search index.
    *   Vendor receives "Account Suspended" urgent notification.

## 4. Edge Cases & Error Handling

| Scenario | System Response |
| :--- | :--- |
| **Document Load Fail** | If verification documents fail to load from storage, show a "Retry" button and toast error: "Could not fetch document. Please try again." |
| **Concurrent Review** | If two Admins review the same application, the first decision wins. The second Admin receives: "This application was already processed by Admin X." |
| **Self-Suspension** | System validation prevents an Admin from suspending a Test Vendor account marked as `SYSTEM_CRITICAL` (if applicable). |

## 5. Assumptions
*   Admin users have successfully authenticated via 2FA before accessing the Vendor Management module (due to PII access).
*   Document storage (AWS S3 / Cloudinary) is reachable.
