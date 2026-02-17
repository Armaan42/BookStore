# Project Setup & Installation

This guide will help you set up the development environment for the Multi-Vendor BookStore.

## Prerequisites

*   **Node.js**: v18 or later
*   **PostgreSQL**: v14 or later
*   **npm** or **yarn** or **pnpm**

## Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-org/bookstore.git
    cd bookstore
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Environment Configuration**:
    Copy the example environment file and update the variables.
    ```bash
    cp .env.example .env
    ```
    Update `DATABASE_URL` and other secrets in `.env`.

## Database Setup

1.  **Start PostgreSQL**: Ensure your database server is running.

2.  **Run Migrations**:
    ```bash
    npx prisma migrate dev
    ```

3.  **Seed Database** (Optional):
    ```bash
    npm run seed
    ```

## Running the Application

### Development Mode

Start both the backend (Express) and frontend (Next.js) servers:

```bash
npm run dev
```
Access the application at `http://localhost:3000`.

### Production Build

```bash
npm run build
npm start
```

## Running Tests

```bash
npm test
```
