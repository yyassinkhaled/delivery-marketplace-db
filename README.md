# Delivery Marketplace DB

A **SQL Server** database for a **Local Business Delivery and Fulfillment Management System**, built for **CSEN 501: Databases I** at the German University in Cairo (GUC), Media Engineering and Technology, Winter 2026.

**Team 50** · Milestone 2 · Instructors: Assoc. Prof. Mervat Abuelkheir and Dr. Mary Mohsen

## Overview

A local delivery marketplace, similar to popular food and pharmacy delivery apps:

- **Partners** register businesses (restaurants and pharmacies) and manage their products.
- **Customers** save addresses and cards, fill carts, check out, and rate the business and rider.
- **Riders** pick up and deliver orders in their zone.
- **Admins** run the platform: approve, reject, or suspend businesses, blacklist customers, and manage zones and vouchers.

The platform works in **zones** (e.g. Maadi, Zamalek). Every business, customer address, and rider belongs to one zone, and every zone has a fixed delivery fee.

## What's in the database

- **25 tables:** Zone, Users, User_Phone, Admin, Partner, Rider, Customer, Address, Card, Business, Business_Phone, Restaurant, Pharmacy, Blacklist, Product, Favorite_Business, Favorite_Product, Voucher, Cart, CartItem, Orders, SubOrder, Delivery, Payment, Feedback
- **Views:** business profiles, pending approvals, top-selling products, ratings and zone summaries
- **Stored procedures:** registration, business moderation, cart and checkout, cancellation and refunds, delivery tracking
- **Functions:** login validation, reports, search, favorites, voucher discounts
- **Error codes:** every procedure returns `0` on success or a negative code (`-1` to `-9`) on failure

## Repository Structure

```text
delivery-marketplace-db/
├── docs/
│   ├── EERD.drawio          # Milestone 1 diagram
│   ├── EERD.png             # Exported image
│   └── Milestone_2_Project_Description.pdf
├── sql/
│   └── Team_50.sql          # Full script: database, tables, views, procedures, functions
└── README.md
```

## Tech Stack

- **Database:** Microsoft SQL Server
- **Tool:** SQL Server Management Studio (SSMS)
- **Diagramming:** draw.io

## Getting Started

1. **Clone** the repo:

   ```bash
   https://github.com/yyassinkhaled/delivery-marketplace-db
   ```

2. **Open** `sql/Team_50.sql` in SSMS.
3. **Run** the whole script on a fresh SQL Server instance. It creates the database `LocalDeliveryMarketplace_Team_50`, then everything in the order of Section 4.
4. **Create the tables** (if the script doesn't already call it):

   ```sql
   EXEC createAllTables;
   ```

5. **Try** a view and a procedure:

   ```sql
   SELECT * FROM allBusinessProfiles;
   SELECT * FROM TopSellingProducts;
   ```

6. **Reset** when needed:

   ```sql
   EXEC dropAllTables;
   EXEC dropAllProceduresFunctionsViews;
   ```

## Team 50

| Student | Name | ID | Responsibility |
|---------|------|----|----------------|
| 1 | Mohamed Adel | 61-2901 | Accounts and admin governance (incl. `Blacklist_Customer`) |
| 2 | Yassin Khaled Samir | 64-29913 | Partners and catalog (incl. `Search_Platform`, `TopSellingProducts`) |
| 3 | Mostafa Elsenosy | 64-26877 | Shopping and ordering (incl. `Checkout_Cart`, `Cancel_Order`) |
| 4 | Mohamed Ayman | 64-5511 | Database, zones, and business moderation (incl. `Suspend_Business`, `Reinstate_Business`) |
| 5 | Mostafa El Hawary | 64-21663 | Riders, ratings, and monitoring (incl. `Reconcile_Order_Totals`, `Recommended_Products`) |

## Course Info

- **Course:** CSEN 501, Databases I, GUC (Media Engineering and Technology)
- **Term:** Winter 2026
- **Milestone 1:** EERD and relational schema
- **Milestone 2:** SQL implementation, submitted 19/11/2026
