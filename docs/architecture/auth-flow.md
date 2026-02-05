# Authentication Flow

## Overview
Secure entry point for all users (Admin, Vendor, User).

## Flow
1.  **Request**: User submits credentials to `/api/auth/login`.
2.  **Verification**: Server verifies hash and checks status (Active/Banned).
3.  **Token Issue**: JWT issued with `role` claim.
4.  **Redirect**: Client redirects based on role:
    *   `ADMIN` -> `/admin`
    *   `VENDOR` -> `/vendor`
    *   `USER` -> `/`
