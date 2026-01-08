
# NoSQL Database Analysis Report - FlexiMart

## Section A: Limitations of RDBMS
The current relational database (RDBMS) like MySQL struggles with "sparse data" where products have different attributes. For example, a laptop requires columns for 'RAM' and 'Processor', while shoes require 'Size' and 'Color'. In a relational system, this would lead to many NULL values or the need for complex, messy tables. 

Additionally, frequent schema changes are difficult; every time FlexiMart adds a new product type (like furniture), the entire table structure must be altered, which can cause system downtime. Finally, storing customer reviews as nested data is inefficient in RDBMS because it requires joining multiple tables, which slows down the system as the number of reviews grows.

## Section B: NoSQL Benefits
MongoDB solves these issues using a **Flexible Schema**. Instead of rigid tables, it uses document structures (JSON-like) where each product only contains the fields it actually needs. This makes adding diverse products very easy. 

MongoDB also uses **Embedded Documents**, allowing us to store customer reviews directly inside the product document. This means we can see a product and all its reviews in one single "look-up," making the website much faster. Lastly, MongoDB offers **Horizontal Scalability**, meaning as FlexiMart grows, we can easily add more cheap servers to handle the extra data rather than buying one giant, expensive machine.

## Section C: Trade-offs
While MongoDB is flexible, it has two main disadvantages compared to MySQL for this catalog:
1. **Data Redundancy**: Because we embed data (like reviews or category names) inside documents, we often repeat information, which uses more storage space.
2. **Complex Transactions**: MongoDB is not as strong as MySQL at handling complex "JOIN" operations or ensuring perfect consistency across multiple tables (ACID compliance), which can make financial reporting more difficult.
