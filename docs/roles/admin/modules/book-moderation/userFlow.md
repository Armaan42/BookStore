# Book Moderation – User Flows

## 1. Scenario: Routine Approval of a New Listing
**Actor**: Content Moderator
**Pre-condition**: Vendor has submitted "The Great Gatsby"; Status is `PENDING_REVIEW`.

### Flowchart
```mermaid
graph TD
    A[Vendor Submits Book] --> B[Moderation Queue]
    B --> C[Admin Reviews Metadata]
    C --> D{Compliant?}
    D -- Yes --> E[Click Approve]
    E --> F[Status: LIVE]
    F --> G[Index in Search]
    D -- No --> H[Reject]
```

1.  **Access**: Admin opens "Moderation Queue".
2.  **Triage**: Sees "The Great Gatsby" (High confidence match with existing ISBN) at top of list.
3.  **Review**:
    *   Checks Cover Image (No explicit content).
    *   Checks Description (No external links/spam).
    *   Verifies ISBN matches Title/Author via external API (optional).
4.  **Action**: Clicks "Approve & Index".
5.  **Result**:
    *   Product Status -> `LIVE`.
    *   Product added to Search Index.
    *   Vendor notified: "Your listing is live."

## 2. Scenario: Rejecting a Policy Violation
**Actor**: Content Moderator
**Context**: Vendor uploaded a PDF ebook disguised as a Physical Book.

### Flowchart
```mermaid
graph TD
    A[Admin Reviews Listing] --> B{Violations?}
    B -- Yes --> C[Click Reject]
    C --> D[Select Reason]
    D --> E[Status: DRAFT/LOCKED]
    E --> F[Notify Vendor]
```

1.  **Review**: Admin notices "Format: PDF" in description but category is "Hardcover".
2.  **Action**: Clicks "Reject".
3.  **Feedback**:
    *   Selects Reason: "Misleading Format / Digital Goods Prohibited".
    *   Note: "We only support physical books currently."
4.  **Result**:
    *   Product Status -> `DRAFT` (Locked).
    *   Vendor receives email with modification instructions.

## 3. Scenario: Handling Duplicate ISBNs
**Actor**: System / Admin
**Context**: Vendor A and Vendor B both submit ISBN 978-0743273565.

1.  **System Detection**: System flags "Potential Duplicate".
2.  **Admin Review**:
    *   Admin views "Conflict Resolution" screen.
    *   Sees Vendor A's description vs Vendor B's description.
3.  **Decision**:
    *   Admin selects "Merge to Master Record".
    *   The system creates a single "Master Product" page.
    *   Vendor A and Vendor B become "Sellers" under that Master Product.

## 4. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **Mass Upload Flood** | If a vendor uploads 10,000 bots via CSV, system flags "Spam Risk" and pauses auto-moderation tools. |
| **Inappropriate Image** | Auto-detection (AI) blurs image and flags "High Priority" for human review. |
