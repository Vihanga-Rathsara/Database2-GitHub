# Database2-GitHub
//Price Revision
UPDATE products
SET unit_price = unit_price*10/100 + unit_price
WHERE category = 'Laptop' AND ( stock > 0 );

//Stock Update
UPDATE products
SET stock = stock + 15
WHERE category = 'Audio' AND product_id = 4 ;

//Order Status Update
UPDATE customer_orders
SET order_status = "Processing"
WHERE total > 50000 AND order_status = 'Pending';

//Clean Old Data 
DELETE from customer_orders
WHERE order_status = 'Cancelled' AND quantity < 2;

//Business Integrity Rules check
DELETE FROM suppliers
WHERE supplier_id = 1;

//Low stock alert
SELECT product_name AS 'Product Title', category AS'Category',stock AS 'Remaining Units' FROM products
WHERE ( stock < 5) AND (stock != 0 );

//Stock Valuation
SELECT product_name AS 'Item', unit_price*stock AS 'Total Inventory Value LKR' FROM products

//High-Value Active Orders
