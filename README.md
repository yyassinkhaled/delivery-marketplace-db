# Delivery Marketplace DB

A **SQL Server** database for a **Local Business Delivery and Fulfillment Management System**, built for **CSEN 501: Databases I** at the German University in Cairo (GUC), Media Engineering and Technology, Winter 2026.

**Team 50** · Instructors: Assoc. Prof. Mervat Abuelkheir and Dr. Mary Mohsen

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

## Repository Contents

```text
delivery-marketplace-db/
├── .gitignore
├── M2-SQL.sql                 # Milestone 2: full SQL script
├── MS1-EERD.drawio            # Milestone 1: EERD diagram
├── MS1-Relation-Schema.pdf    # Milestone 1: relational schema
└── README.md
```

## Tech Stack

- **Database:** Microsoft SQL Server
- **Tool:** SQL Server Management Studio (SSMS)
- **Diagramming:** draw.io

## Getting Started

1. **Clone** the repo:

   ```bash
   git clone https://github.com/yyassinkhaled/delivery-marketplace-db.git
   ```

2. **Open** `M2-SQL.sql` in SSMS.
3. **Run** the whole script on a fresh SQL Server instance. It creates the database `LocalDeliveryMarketplace_Team_50`, then the tables, views, procedures, and functions.
4. **Try** a view:

   ```sql
   SELECT * FROM allBusinessProfiles;
   SELECT * FROM TopSellingProducts;
   ```

5. **Reset** when needed:

   ```sql
   EXEC dropAllTables;
   EXEC dropAllProceduresFunctionsViews;
   ```

## Team 50

| Student | Name | Responsibility |
|---------|------|----------------|
| 1 | Mohamed Adel | Accounts and admin governance (incl. `Blacklist_Customer`) |
| 2 | Yassin Khaled Samir | Partners and catalog (incl. `Search_Platform`, `TopSellingProducts`) |
| 3 | Mostafa Elsenosy | Shopping and ordering (incl. `Checkout_Cart`, `Cancel_Order`) |
| 4 | Mohamed Ayman | Database, zones, and business moderation (incl. `Suspend_Business`, `Reinstate_Business`) |
| 5 | Mostafa El Hawary | Riders, ratings, and monitoring (incl. `Reconcile_Order_Totals`, `Recommended_Products`) |

## Course Info

- **Course:** CSEN 501, Databases I, GUC (Media Engineering and Technology)
- **Term:** Winter 2026
- **Milestone 1:** EERD and relational schema
- **Milestone 2:** SQL implementation
