# Factory Management System

**A desktop application for running a factory's office: sales, stock, equipment, suppliers, customers and staff, on one MySQL database.** Built with JavaFX in 2024.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/UI-JavaFX-1a6fb0)
![MySQL](https://img.shields.io/badge/database-MySQL-4479A1?logo=mysql&logoColor=white)

## Data model

Thirteen tables connect who sold what to whom, and where each product and machine is stored.

![Entity-relationship diagram with 13 tables: product, sales, customer, employee, storage, equipment, supplier, their phone tables and the tables that join them](WhatsApp%20Image%202024-06-09%20at%2022.33.42_73199d73.jpg)

## Screens

| Screen | Purpose |
|---|---|
| Sign in, sign up | Employee accounts |
| Centre | The way to everything else |
| Sell | Record a sale: customer, product, amount and payment method |
| Items, storage | Products, equipment and where they are kept |
| Customers, suppliers, employees | Add, edit, search and remove records |
| Reports | Summaries of the stored data |

## Code

| File | Contents |
|---|---|
| [`Royal Factor Data Base.sql`](Royal%20Factor%20Data%20Base.sql) | Tables and sample data, all of it invented |
| `database/*.fxml` | One layout for each screen |
| `database/*Controller.java` | One controller for each screen |
| `database/DatabaseConnection.java` | The MySQL connection |

## Status

An early project, kept to show the database design. It does not run straight from a clone:

- `pom.xml` has no MySQL driver and names a main class that does not exist.
- The sources are not in Maven's folder layout.
- The SQL script creates `employee` before the table it depends on.
