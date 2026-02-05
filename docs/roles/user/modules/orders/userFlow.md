# Orders – User Flows

## 1. Scenario: Tracking a Package
**Actor**: Customer
**Context**: Order #101 has been shipped.

### Flowchart
```mermaid
graph TD
    A[Order History] --> B[Click 'Track Package']
    B --> C[Fetch Carrier API]
    C --> D[Show Map & Status]
    D --> E[Status: 'Out for Delivery']
```

1.  **Access**: User receives email "Your package is arriving today".
2.  **View**: Clicks link to Order Detail page.
3.  **Detail**: Sees "FedEx: 12345".
4.  **Map**: System renders a visual map showing the package near their city.

## 2. Scenario: Initiating a Return
**Actor**: Customer
**Context**: Book arrived damaged.

### Flowchart
```mermaid
graph TD
    A[Order Detail] --> B[Click 'Return Item']
    B --> C[Select Reason: Damaged]
    C --> D[Upload Photo]
    D --> E[Submit Request]
    E --> F[Vendor Notified]
    F --> G[Wait for Approval]
```

1.  **Action**: User selects "The Hobbit" from Order #101.
2.  **Form**: Selects "Received Damaged Item". Uploads photo of bent cover.
3.  **Submit**: System creates a Dispute Ticket / Return Request.
4.  **Feedback**: "Vendor has 48 hours to respond."

## 3. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **Tracking API Down** | Show "Tracking details currently unavailable, please check back later" but display the raw Tracking Number. |
| **Return Window Closed** | If user tries to return item after 30 days, the "Return" button is disabled (Greyed out) with tooltip "Return window expired on [Date]". |
