
# Database Schema Documentation

## 1. Entity-Relationship Description
### ENTITY: customers
- Purpose: Stores customer information[cite: 100].
- Attributes:
  - customer_id: Unique identifier (Primary Key)[cite: 102].
  - first_name: Customer's first name[cite: 103].
  - last_name: Customer's last name.
  - email: Unique contact address (not null)[cite: 53].
  - phone: Standardized contact number[cite: 54].
  - city: Customer location[cite: 55].
  - registration_date: Date of joining[cite: 56].
- Relationships: One customer can place MANY orders (1:M with orders table)[cite: 106].

### ENTITY: products
- Purpose: Stores product details[cite: 58].
- Attributes: product_id (PK), product_name, category, price, stock_quantity[cite: 59, 60, 61, 62, 63].

### ENTITY: orders
- Purpose: Stores order headers[cite: 65].
- Attributes: order_id (PK), customer_id (FK), order_date, total_amount, status[cite: 66, 67, 68, 69, 70].

### ENTITY: order_items
- Purpose: Stores line items for each order[cite: 73].
- Attributes: order_item_id (PK), order_id (FK), product_id (FK), quantity, unit_price, subtotal[cite: 74, 75, 76, 77, 78, 79].

## 2. Normalization Explanation (3NF)
This design is in Third Normal Form (3NF) because all attributes are functionally dependent only on the primary key[cite: 108, 109]. There are no transitive dependencies; for example, product prices are tied to product IDs, not order IDs[cite: 109]. This avoids update anomalies because a price change only happens in one row in the 'products' table, and delete anomalies because deleting an order doesn't delete the product information[cite: 110].

## 3. Sample Data Representation [cite: 111]
### Table: customers
| customer_id | first_name | last_name | email |
| :--- | :--- | :--- | :--- |
| 1 | Rahul | Sharma | rahul.sharma@gmail.com |

### Table: products
| product_id | product_name | category | price |
| :--- | :--- | :--- | :--- |
| 1 | Samsung Galaxy S21 | Electronics | 45999.00 |
