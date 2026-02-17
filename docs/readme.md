# BookStore Documentation Hub

Welcome to the **Multi-Vendor BookStore Project**. This directory contains the complete conceptual and technical blueprints for the platform. We follow a **Docs-First** approach, meaning every feature, user flow, and permission is documented *before* implementation.

## Project Structure Overview

The documentation is strictly organized hierarchically:

```text
docs/
├── architecture/           # Technical backbone
│   ├── overview.md         # Tech stack (Next.js, Express, Postgres) & Modular Monolith design
│   ├── auth-flow.md        # How login/registration works
│   └── permissions.md      # Matrix of what Admins vs Vendors vs Users can do
│
├── roles/                  # The core experiences, split by User Persona
│   │
│   ├── admin/              # SUPERUSER: Runs the platform
│   │   ├── modules/
│   │   │   ├── vendor-management/  # Onboarding & Verifying sellers
│   │   │   ├── book-moderation/    # Approving/Rejecting book listings
│   │   │   └── order-control/      # Resolving disputes & global order view
│   │   └── permissions.md          # Admin-specific privileges
│   │
│   ├── vendor/             # SELLER: Manages their own little shop
│   │   ├── modules/
│   │   │   ├── book-management/    # CRUD for Inventory (ISBN, Stock, Price)
│   │   │   ├── order-management/   # Fulfillment (Pick -> Pack -> Ship)
│   │   │   └── earnings/           # Wallet, Payouts & Invoices
│   │   └── permissions.md          # Vendor-specific access
│   │
│   └── user/               # CUSTOMER: Buys books
│       ├── modules/
│       │   ├── browse-books/       # Search, Filtering, Vendor Storefronts
│       │   ├── cart-checkout/      # Split-Order logic & Payment
│       │   └── orders/             # Tracking packages & Returns
│       └── permissions.md          # Customer capabilities
│
└── glossary.md             # Dictionary of terms like "Split-Order" and "Commission"
```

## How to Navigate

1.  **New to the Project?**
    *   Start with **[Architecture Overview](architecture/overview.md)** to understand the big picture.
    *   Read **[Setup Guide](setup.md)** to get the project running locally.
    *   Check the **[Glossary](glossary.md)** for domain-specific jargon.

2.  **Developing a Feature?**
    *   Go to the specific **Role Folder** (e.g., `roles/vendor/`).
    *   Find the relevant **Module** (e.g., `modules/order-management/`).
    *   Read the **`README.md`** for context and logic.
    *   Review the **`userFlow.md`** for diagrams and step-by-step behavior.

## Project Goals
*   **Multi-Vendor Support**: Allow thousands of independent sellers.
*   **Trust & Safety**: Strong moderation tools for Admins.
*   **Seamless Buying**: Unified cart experience even when buying from multiple sources.