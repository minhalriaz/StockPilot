# StockPilot
### Smart Inventory & Supply Chain Management System

**Manage Stock. Track Sales. Grow Your Business.**

StockPilot is a web-based Smart Inventory and Supply Chain Management System designed to simplify and streamline inventory and business operations for multi-type businesses, including retail stores, grocery shops, electronics stores, cosmetics shops, clothing stores, and wholesale businesses.

The system provides a centralized platform to manage products, inventory, suppliers, purchases, sales, and multiple business branches. It aims to reduce manual errors, improve stock accuracy, enhance operational efficiency, and support better business decisions through organized inventory tracking and analytical reporting.

---

## Project Overview

Managing inventory manually can lead to stock miscalculations, misplaced records, delayed updates, and difficulties in monitoring business operations across multiple branches.

StockPilot aims to address these challenges by providing a centralized and user-friendly web application where business owners and authorized employees can monitor and manage their business activities efficiently.

The system is designed to support different types of businesses through a flexible and adaptable inventory management structure.

## Key Features

### 1. Dashboard & Business Management
- Centralized business dashboard.
- Business and multiple branch management.
- Overview of sales, purchases, and inventory activities.
- Role-based access for different users.

### 2. Product & Inventory Management
- Add, update, and manage products.
- Organize products by categories and subcategories.
- Track branch-wise stock availability.
- Monitor stock movements and inventory updates.
- Low-stock notifications and alerts.

### 3. Supplier & Purchase Management
- Manage supplier information.
- Record purchase orders and transactions.
- Track purchased products and received stock.
- Maintain purchase history.

### 4. Sales & Invoice Management
- Record sales transactions.
- Generate and manage invoices.
- Maintain sales history.
- Manage product returns.

### 5. Multi-Branch Stock Management
- Monitor inventory across multiple branches.
- Transfer stock between branches.
- Track stock transfer history.
- Maintain updated branch-wise inventory records.

### 6. Reports & Analytics
- Generate sales and purchase reports.
- Analyze inventory status.
- Monitor low-stock products.
- View business performance through graphical reports.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend Development |
| Supabase | Backend Services |
| PostgreSQL | Relational Database |
| Supabase Auth | User Authentication |
| Recharts | Data Visualization & Analytics |
| Figma | UI/UX Design |
| Git & GitHub | Version Control and Collaboration |

---

## System Users

StockPilot is designed to support different user roles:

- **Business Owner / Admin:** Manages business information, branches, users, products, and overall operations.
- **Manager:** Monitors branch operations, inventory, purchases, and sales.
- **Employee / Staff:** Performs authorized daily inventory and sales activities.

Access to system features will depend on assigned user permissions.

---

## Project Objectives

- Develop a centralized inventory management solution.
- Simplify stock and product management.
- Improve inventory accuracy and transparency.
- Streamline purchasing and sales operations.
- Enable efficient multi-branch inventory monitoring.
- Provide useful reports for business decision-making.
- Design a scalable and adaptable system for different business types.

---

## Project Architecture

StockPilot follows a web-based client-server architecture.

- **Frontend:** React.js provides the user interface and dashboard.
- **Backend Services:** Supabase handles authentication and backend operations.
- **Database:** PostgreSQL stores business, product, inventory, sales, and purchase information.
- **Visualization:** Recharts presents business data through charts and reports.

---

## Project Setup

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- Git
- A Supabase account

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/StockPilot.git
```

**2. Navigate to the project directory**

```bash
cd StockPilot
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file in the project root and add the required Supabase configuration:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

**5. Start the development server**

```bash
npm run dev
```

*Note: These setup instructions assume a Vite-based React project. Update them if a different project structure is used.*

---

## Academic Information

**Course:** CSE 3224 – Information System Design & Software Engineering Lab

**Department:** Computer Science and Engineering

**Institution:** Ahsanullah University of Science and Technology (AUST)

**Project Group:** Group 4

### Project Team

| Name | Student ID |
|---|---|
| Sihab Hasan | 20230204060 |
| Minhal Riaz | 20230204066 |
| Emon Roy | 20230204076 |

---

## Project Status

**Current Status:** Under Development

StockPilot is being developed as an academic project. Features and functionalities may be updated as the development process progresses.

---

## Future Enhancements

- Barcode-based product identification.
- Product expiry date tracking.
- Advanced inventory analytics.
- Demand forecasting and smart restocking suggestions.
- CSV-based product data import and export.
- Advanced purchase approval workflows.

---

## Contribution

This project is developed collaboratively by the StockPilot project team as part of the CSE 3224 Information System Design & Software Engineering Lab.

---

## License

This project is developed for academic purposes. No open-source license has been assigned yet.

---

**StockPilot — Manage Stock. Track Sales. Grow Your Business.**
