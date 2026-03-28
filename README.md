Create database KPMG_WAREHOUSE; 
 # CURRENT STOCK VS TRANSACTIONS(INWARD AND OUTWARD)  
use KPMG_WAREHOUSE;
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(50),
    category VARCHAR(50),
    price DECIMAL(10,2)
);

CREATE TABLE stock (
    stock_id INT PRIMARY KEY,
    product_id INT,
    quantity INT,
    last_updated DATE,
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE TABLE transactions (
    transaction_id INT PRIMARY KEY,
    product_id INT,
    transaction_type VARCHAR(10), -- IN / OUT
    quantity INT, 

    transaction_date DATE,
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);     

INSERT INTO products VALUES
(1, 'Laptop', 'Electronics', 50000),
(2, 'Mouse', 'Electronics', 500),
(3, 'Chair', 'Furniture', 3000);

INSERT INTO stock VALUES
(1, 1, 10, '2026-03-01'),
(2, 2, 50, '2026-03-01'),
(3, 3, 20, '2026-03-01');

INSERT INTO transactions VALUES
(1, 1, 'IN', 5, '2026-03-05'),
(2, 1, 'OUT', 2, '2026-03-06'),
(3, 2, 'OUT', 10, '2026-03-07'),
(4, 3, 'IN', 5, '2026-03-08'); 
 
SELECT p.product_name, s.quantity
FROM products p
JOIN stock s ON p.product_id = s.product_id;    
 
SELECT 
    product_id,
    SUM(CASE WHEN transaction_type = 'IN' THEN quantity ELSE 0 END) AS total_in,
    SUM(CASE WHEN transaction_type = 'OUT' THEN quantity ELSE 0 END) AS total_out
FROM transactions
GROUP BY product_id;
  
  
# lower stock alert
SELECT p.product_name, s.quantity
FROM products p
JOIN stock s ON p.product_id = s.product_id
WHERE s.quantity < 10; 

# most sold product 
SELECT p.product_name, SUM(t.quantity) AS total_sold
FROM transactions t
JOIN products p ON t.product_id = p.product_id
WHERE t.transaction_type = 'OUT'
GROUP BY p.product_name
ORDER BY total_sold DESC
LIMIT 1; 
 
 
#Update Stock After Transactions
UPDATE stock s
JOIN (
    SELECT product_id,
           SUM(CASE WHEN transaction_type = 'IN' THEN quantity ELSE -quantity END) AS net_change
    FROM transactions
    GROUP BY product_id
) t ON s.product_id = t.product_id
SET s.quantity = s.quantity + t.net_change; 
