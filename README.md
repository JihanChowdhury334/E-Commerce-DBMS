# E-Commerce DBMS

An Oracle database for a small online shop, with a PHP interface and shell
scripts around it. Built by Jihan Chowdhury for CPS510 (Database Systems I) at
Toronto Metropolitan University in fall 2025.

[Watch the demo video](https://github.com/JihanChowdhury334/E-Commerce-DBMS/releases/download/v1.0/Loom.Message.-.24.November.2025.1.mp4)

## What is in it

- **A normalized schema of 11 tables** with primary, foreign, unique and check
  constraints, plus 3 reporting views.
- **A PHP interface** to search, add, edit and delete records. Values from
  forms are passed as bound parameters, which prevents SQL injection.
- **Three reports** using joins, aggregation and subqueries.
- **Shell scripts** that drop, build, fill and query the database from a
  terminal menu.

## Schema

| Table | Holds |
|---|---|
| `Users` | Everyone with an account; email is unique |
| `Staff`, `Student` | Extra details for a user of that kind, sharing the user's id |
| `Department` | Departments |
| `Product` | The catalogue, with price and stock |
| `Orders`, `Order_Product` | Orders and the products in each, joined many-to-many |
| `Payment` | Payments for an order |
| `Review` | A user's rating of a product, 1 to 5 |
| `ReturnRequest` | Requests to return a product from an order |
| `Report` | Reports written by staff |

| View | Shows |
|---|---|
| `Staff_Report_Summary` | Number of reports per staff member |
| `VW_TOP_RATED_PRODUCTS` | Products by rating |
| `VW_SALES_SUMMARY` | Units sold and revenue per product |

The full definition is in [`ecm.sql`](ecm.sql).

## Reports

| Page | Question it answers |
|---|---|
| [`queries/query1.php`](queries/query1.php) | What is in each order, and who placed it? |
| [`queries/query2.php`](queries/query2.php) | How do products compare on sales, revenue and rating? |
| [`queries/query3.php`](queries/query3.php) | Which customers spend more than average? |

## Run it

You need an Oracle database and PHP with the OCI8 extension.

```bash
git clone https://github.com/JihanChowdhury334/E-Commerce-DBMS.git
cd E-Commerce-DBMS
cp .env.example .env      # then fill in your Oracle details
php -S localhost:8000
```

Open http://localhost:8000, then choose **Create Tables** and **Populate
Tables**.

To use the scripts instead, put your Oracle login in the `sqlplus64` line of
each `.sh` file and run `bash menu.sh`. Do not commit those files afterwards.

## Limits

This is coursework, meant to be run locally or on the course server. Before it
could face the public it would need:

- a login, because anyone who can open the pages can change the data
- deletes that use a form with a CSRF token rather than a link
- a clear message when a delete is refused because other records depend on it
- automated tests
