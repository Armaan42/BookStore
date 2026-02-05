# Book Management Module

## 1. Module Purpose
The **Book Management Module** allows vendors to build and maintain their product catalog. It is the primary input mechanism for the marketplace's supply.

### Why This Module Exists
To provide vendors with an intuitive interface to list books, manage stock levels, and update pricing strategies without needing direct database access.

## 2. Scope & Responsibilities
*   **CRUD Operations**: Create, Read, Update, Delete (Soft) book listings.
*   **Stock Management**: Real-time updates to quantity-on-hand.
*   **Pricing**: Setting base price and discount prices.
*   **Media**: Uploading book covers and preview images.

## 3. Key Features
1.  **ISBN Lookup**: "Magic Fill" feature where entering an ISBN auto-populates Title, Author, and Publisher info.
2.  **Bulk Tools**: CSV import/export for large inventory updates.
3.  **Status Dashboard**: View products by status (`Live`, `Draft`, `Rejected`, `OOS`).
4.  **Low Stock Alerts**: Configurable notifications when inventory drops below threshold.

## 4. Conceptual Data Entities
*   **VendorProduct**: The vendor-specific offer (`price`, `condition`, `stock`).
*   **MasterBook** (Optional): The global book record (`title`, `author`, `isbn`).
*   **InventoryLog**: History of stock changes (+50, -1 sold).

## 5. Dependencies
*   **Book Moderation (Admin)**: All new listings must pass through here.
*   **Image Service**: For hosting book covers.
*   **Admin Settings**: Determines commission rates which might affect pricing display.

## 6. States
*   **Draft**: Saved locally, not submitted.
*   **Pending**: Submitted to admin, awaiting review.
*   **Live**: Visible to customers.
*   **Out_Of_Stock**: Visible but not purchasable.

## 7. Security & Permissions
*   **Role**: `VENDOR_ADMIN` or `VENDOR_STAFF`.
*   **Constraints**: Vendor A cannot view or edit Vendor B's products.
