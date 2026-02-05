# Browse Books – User Flows

## 1. Scenario: Purchasing a Specific Book (Search)
**Actor**: Customer
**Goal**: Find "The Hobbit" and buy the cheapest copy.

### Flowchart
```mermaid
graph TD
    A[Home Page] --> B[Search 'The Hobbit']
    B --> C[Results List]
    C --> D[Click 'The Hobbit' Master Page]
    D --> E[View 'All Sellers']
    E --> F[Sort by: Price Low to High]
    F --> G[Select Vendor: 'CheapBooks Inc']
    G --> H[Add to Cart]
```

1.  **Search**: User types "The Hobbit".
2.  **Results**: System returns matches. Top hit is the Master Record.
3.  **Comparison**:
    *   System shows "Available from 15 sellers".
    *   Vendor A: $10 (New) + $5 Shipping.
    *   Vendor B: $8 (Used) + Free Shipping.
4.  **Selection**: User chooses Vendor B.
5.  **Action**: User adds to cart.

## 2. Scenario: Exploring a Vendor's Store
**Actor**: Customer
**Context**: User liked the service from "RareFinds Books" and wants to see what else they sell.

### Flowchart
```mermaid
graph TD
    A[Order History] --> B[Click Vendor Name]
    B --> C[Vendor Profile Page]
    C --> D[View 'Seller Rating']
    C --> E[Browse 'Items for Sale']
    E --> F[Filter: Sci-Fi]
    F --> G[Click Book]
```

1.  **Entry**: User clicks "RareFinds Books" on a product page.
2.  **Landing**: Vendor Profile loads with Banner, Logo, and "98% Positive" badge.
3.  **Discovery**: User uses the *Vendor-Specific Search* bar to look for "Asimov" within this store only.

## 3. Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **0 Results** | Show "No results found" and recommend broad categories or spell-check suggestions ("Did you mean...?"). |
| **Region Lock** | If a book is physically physically restricted from shipping to the user's IP location, show "Not available in your region". |
