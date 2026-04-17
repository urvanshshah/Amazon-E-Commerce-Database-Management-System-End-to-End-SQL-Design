# Amazon-E-Commerce-Database-Management-System-End-to-End-SQL-Design
Amazon E-Commerce Database Management System : End-to-End SQL Design

Designed and implemented a fully normalized relational database system simulating Amazon's B2C e-commerce operations.

• Architected a 9-table schema (CUSTOMER, PRODUCT, SUPPLIER, ORDERS, PAYMENT, STAFF, CUSTOMERCARE, CART, SUPPLIES) with proper normalization, primary/foreign key constraints, and a fully documented ER diagram modeling real-world e-commerce workflows including order placement, payment processing, cart management, supplier relationships, and customer support.
• Built 3 analytical views (CustomerOrderDetails, ProductAvailability, CustomerCareInteractions) for sales insights, inventory tracking, and support interaction reporting.
• Implemented advanced SQL components: an audit trigger (trg_ProductAudit) for change tracking, a stored procedure (GetCustomerOrders) for parameterized order retrieval, a scalar UDF (CalculateTotalCost) for discount-applied cost calculations, and a cursor (ProductCursor) for row-level inventory processing.
• Integrated Python with SQLite3 to programmatically execute queries and simulate database operations end-to-end, bridging database design with application-layer interaction.

Tech: Microsoft SQL Server 2017 · T-SQL · Python · SQLite3 · Relational Modeling · ER Diagrams · Stored Procedures · Triggers · UDFs · Cursors
