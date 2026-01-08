
# Task 3.1: Star Schema Design Documentation

## Section 1: Schema Overview
**FACT TABLE: fact_sales**
- **Grain**: One row per product per order line item[cite: 239].
- **Business Process**: Sales transactions[cite: 240].
- **Measures (Numeric Facts)**:
  - `quantity_sold`: Number of units sold[cite: 242].
  - `unit_price`: Price per unit at time of sale[cite: 243].
  - `discount_amount`: Discount applied[cite: 244].
  - `total_amount`: Final amount (quantity × unit_price - discount)[cite: 245].
- **Foreign Keys**:
  - `date_key` → `dim_date`[cite: 247].
  - `product_key` → `dim_product`[cite: 248].
  - `customer_key` → `dim_customer`[cite: 249].

**DIMENSION TABLE: dim_date**
- **Purpose**: Date dimension for time-based analysis[cite: 251].
- **Type**: Conformed dimension[cite: 252].
- **Attributes**:
  - `date_key (PK)`: Surrogate key (integer, format: YYYYMMDD)[cite: 254].
  - `full_date`: Actual date[cite: 255].
  - `day_of_week`: Monday, Tuesday, etc.[cite: 256].
  - `month`: 1-12[cite: 257].
  - `month_name`: January, February, etc.[cite: 258].
  - `quarter`: Q1, Q2, Q3, Q4[cite: 259].
  - `year`: 2023, 2024, etc.[cite: 260].
  - `is_weekend`: Boolean[cite: 261].

**DIMENSION TABLE: dim_product**
- **Purpose**: Stores product details for filtering and grouping[cite: 262].
- **Attributes**:
  - `product_key (PK)`: Surrogate key[cite: 304].
  - `product_id`: Original source ID[cite: 305].
  - `product_name`: Name of the item[cite: 306].
  - `category`: Product category[cite: 307].
  - `subcategory`: Specific subcategory[cite: 308].
  - `unit_price`: Current unit price[cite: 309].

**DIMENSION TABLE: dim_customer**
- **Purpose**: Stores customer demographics for segmentation[cite: 262].
- **Attributes**:
  - `customer_key (PK)`: Surrogate key[cite: 312].
  - `customer_id`: Original source ID[cite: 313].
  - `customer_name`: Full name[cite: 314].
  - `city`: Customer city[cite: 315].
  - `state`: Customer state[cite: 316].
  - `customer_segment`: Marketing segment[cite: 317].

## Section 2: Design Decisions
**Why you chose this granularity (transaction line-item level)**:
Choosing the transaction line-item level allows FlexiMart to capture the most detailed data possible[cite: 265]. This granularity ensures we can analyze specific product performance within a single order, rather than just looking at the order total, which is vital for inventory and category management.

**Why surrogate keys instead of natural keys**:
Surrogate keys are utilized because they are simple integers that make joining large tables significantly faster than using text-based natural keys[cite: 266]. They also provide a buffer against changes in the source system; if a product's natural ID changes in the main database, the Data Warehouse's history remains intact.

**How this design supports drill-down and roll-up operations**:
The hierarchy within the dimension tables allows for seamless navigation[cite: 267]. A user can **drill-down** from yearly revenue to specific months or days because of the detailed `dim_date` attributes. Conversely, the business can **roll-up** individual line-item sales into high-level totals by `category` or `city` for executive reporting.

## Section 3: Sample Data Flow
- **Source Transaction**: Order #101, Customer "John Doe", Product "Laptop", Qty: 2, Price: 50000[cite: 271].
- **fact_sales**: `{date_key: 20240115, product_key: 5, customer_key: 12, quantity_sold: 2, unit_price: 50000, total_amount: 100000}`[cite: 273, 274, 275, 276, 277, 278, 279].
- **dim_date**: `{date_key: 20240115, full_date: '2024-01-15', month: 1, quarter: 'Q1'}`[cite: 281].
- **dim_product**: `{product_key: 5, product_name: 'Laptop', category: 'Electronics'}`[cite: 282].
- **dim_customer**: `{customer_key: 12, customer_name: 'John Doe', city: 'Mumbai'}`[cite: 283].
