# StockPilot
### Smart Inventory & Supply Chain Management System

**Manage Stock. Track Sales. Grow Your Business.**

StockPilot is a web-based inventory and supply chain management system designed to help small and medium-sized businesses efficiently manage products, inventory, suppliers, purchases, sales, and multiple business branches through a centralized platform.

The system aims to simplify business operations, reduce manual record-keeping, improve inventory accuracy, and provide useful insights through a responsive web dashboard.

---

## Project Overview

Many small and medium-sized businesses face challenges in managing their inventory, tracking sales, monitoring stock levels, and maintaining supplier records. Manual processes can lead to inaccurate stock information, operational delays, and difficulties in managing multiple branches.

StockPilot addresses these challenges by providing a centralized web-based solution that connects essential business operations in one system.

## Objectives

- Simplify inventory and stock management.
- Manage products and categories efficiently.
- Track purchases, sales, and stock movements.
- Support multiple business branches.
- Manage supplier information and purchase records.
- Provide role-based access for different users.
- Generate useful inventory and sales reports.
- Reduce manual errors and improve operational efficiency.

## Key Features

### 1. User Authentication & Role Management
- Secure user login and logout.
- Role-based access control.
- Different permissions for business owners, managers, and employees.

### 2. Product Management
- Add, update, and manage products.
- Organize products by categories.
- Maintain product details, prices, and stock information.
- Search and filter products.

### 3. Inventory Management
- Monitor available stock.
- Track stock-in and stock-out activities.
- Maintain branch-wise inventory.
- Generate low-stock alerts.
- Maintain stock movement history.

### 4. Supplier & Purchase Management
- Manage supplier information.
- Create and track purchase records.
- Record received products.
- Maintain purchase history.

### 5. Sales & Invoice Management
- Record sales transactions.
- Generate invoices.
- Maintain sales history.
- Manage product returns.

### 6. Multi-Branch Management
- Manage multiple business branches.
- Monitor branch-wise stock.
- Transfer inventory between branches.
- Track stock transfer history.

### 7. Reports & Analytics
- View sales and purchase summaries.
- Monitor inventory levels.
- Analyze business performance.
- Visualize data through interactive charts.

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MySQL Server |
| Authentication | JWT & bcrypt |
| Charts & Analytics | Recharts |
| UI/UX Design | Figma |
| Version Control | Git & GitHub |
| Development Environment | Visual Studio Code |

## System Architecture

StockPilot follows a three-tier web application architecture:

1. **Presentation Layer:** React.js provides the responsive user interface.
2. **Application Layer:** Node.js and Express.js handle API requests, authentication, authorization, validation, and business logic.
3. **Database Layer:** MySQL Server stores and manages business, user, product, inventory, purchase, and sales information.

The frontend communicates with the backend through REST APIs.

## User Roles

| Role | Responsibilities |
|---|---|
| Business Owner | Manage business operations, branches, users, and reports |
| Branch Manager | Manage branch inventory, purchases, and sales |
| Inventory Staff | Manage products and stock movements |
| Sales Staff | Handle sales transactions and invoices |

## Project Structure

```text
StockPilot/
│
├── client/                 # React.js frontend
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── assets/
│       ├── services/
│       └── App.jsx
│
├── server/                 # Node.js + Express backend
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── services/
│   └── server.js
│
├── database/               # MySQL database scripts
│   └── schema.sql
│
├── docs/                   # Project documentation
│
├── .gitignore
└── README.md
```

*Note: The structure represents the planned organization and may change during development.*

## Installation & Setup

### Prerequisites

Make sure the following tools are installed:

- Node.js and npm
- MySQL Server
- MySQL Workbench (optional)
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/StockPilot.git
cd StockPilot
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the server directory:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=stockpilot
JWT_SECRET=your_secret_key
```

Configure your MySQL database and import the project database schema when it becomes available.

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Open the local development URL shown in the terminal.

*The setup commands and environment variables will be finalized as the project implementation progresses.*

## Project Status

**Status:** In Development

StockPilot is being developed as an academic project for the Information System Design & Software Engineering Lab.

Core modules are planned to be implemented incrementally, followed by integration, testing, and deployment.

## Future Enhancements

- Barcode-assisted product lookup.
- Product expiry tracking.
- CSV-based product import.
- Configurable purchase approval.
- Inventory demand forecasting.
- Advanced business analytics.



---

**StockPilot — Manage Stock. Track Sales. Grow Your Business.**
