# Book Moderation Module

## 1. Module Purpose
The **Book Moderation Module** empowers Admins to maintain the quality, legality, and accuracy of the platform's catalog. It acts as a gatekeeper for vendor-submitted content.

### Why This Module Exists
To prevent spam, counterfeit books, inappropriate content, or duplicate listings (same ISBN, different title) that degrade the customer experience.

## 2. Scope & Responsibilities
*   **Content Review**: Inspecting book covers, descriptions, and metadata for policy violations.
*   **Duplicate Merging**: Identifying and resolving conflicts when multiple vendors list the same ISBN.
*   **Categorization**: Ensuring books are placed in the correct global categories (e.g., "Science Fiction" vs "Science").

## 3. Key Features
1.  **Moderation Queue**: A FIFO (First-In-First-Out) dashboard of products pending approval.
2.  **Diff Viewer**: (For updates) Visualizing what changed in a product listing (e.g., price spike or description change).
3.  **Rejection Feedback Loop**: Structured tools to reject listings with specific reasons sent back to the vendor.
4.  **Takedown Management**: Handling DMCA requests or manual removal of live books.

## 4. Conceptual Data Entities
*   **ProductDraft**: A temporary record of a vendor's submission.
*   **ModerationTicket**: Tracks the review process (`product_id`, `admin_id`, `status`, `rejection_reason`).
*   **GlobalCategory**: The master taxonomy of genres.

## 5. Dependencies
*   **Book Management (Vendor)**: The source of incoming data.
*   **Notification Service**: To alert vendors of approval/rejection.
*   **Search Engine**: Needs to index approved books immediately.

## 6. States
*   **Success**: Product is `LIVE` (Visible in search).
*   **Failure**: Product is `REJECTED` (returned to Vendor) or `BANNED` (permanently removed).

## 7. Security & Permissions
*   **Role**: `CONTENT_MODERATOR` or `ADMIN`.
*   **Constraints**: Moderators cannot edit the *price* of a vendor's book (financial integrity), only metadata.
