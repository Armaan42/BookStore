# Book Management – User Flows

## 1. Scenario: Listing a Book via ISBN
**Actor**: Vendor
**Goal**: List a copy of "Dune" quickly.

### Flowchart
```mermaid
graph TD
    A[Vendor Input ISBN] --> B[Fetch External Metadata]
    B --> C[Pre-fill Form]
    C --> D[Vendor Adds Price/Stock]
    D --> E[Click Publish]
    E --> F[Status: PENDING_REVIEW]
```

1.  **Input**: Vendor navigates to "Add Product" and types ISBN `978-0441172719`.
2.  **System Action**: Fetches metadata (Title: Dune, Author: Frank Herbert) from external API (Google Books/OpenLibrary).
3.  **Form Fill**: Pre-fills the form.
4.  **Customization**:
    *   Vendor sets Price: `$15.00`.
    *   Vendor sets Condition: `New`.
    *   Vendor sets Stock: `50`.
5.  **Submit**: Vendor clicks "Publish".
6.  **Result**: Product moves to `PENDING_REVIEW` (or `LIVE` if auto-approve is on).

## 2. Scenario: Bulk Updating Stock
**Actor**: Vendor
**Goal**: Update inventory for 100 items after a warehouse shipment.

### Flowchart
```mermaid
graph TD
    A[Export CSV] --> B[Edit Stock Offline]
    B --> C[Upload CSV]
    C --> D[System Validation]
    D --> E{Errors?}
    E -- No --> F[Update Database]
    E -- Yes --> G[Show Error Report]
```

1.  **Export**: Vendor clicks "Export Inventory CSV".
2.  **Offline Edit**: Opens CSV in Excel, updates `stock_quantity` column.
3.  **Import**: Uploads the modified CSV to "Bulk Update".
4.  **Validation**:
    *   System checks for negative numbers or invalid IDs.
    *   System shows "Processing 100 records...".
5.  **Completion**: Success report shows "100 updated, 0 errors".

## 3. Scenario: Fixing a Rejected Listing
**Actor**: Vendor
**Context**: Admin rejected a listing due to "Blurry Cover".

1.  **Notification**: Vendor sees red badge on "My Inventory".
2.  **Action**: Filters list by status `REJECTED`.
3.  **Edit**: Opens the product. Top banner shows: "Rejection Reason: Cover image is too low resolution."
4.  **Correction**: Vendor uploads a High-Res image.
5.  **Resubmit**: Clicks "Submit for Review".
6.  **Result**: Status changes to `PENDING_REVIEW`.

## 4. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **Price = 0** | Validation Error: "Price must be greater than 0.00". |
| **Negative Stock** | Validation Error: "Stock cannot be negative". |
| **Concurrent Sale** | If vendor tries to set stock to 5 but a customer buys 1 in that second, the system accepts the update but logs the logical conflict for reconciliation. |
