Instagram Thrift Creator Store – Database Schema

This repository contains the database design for the Instagram Thrift Creator Store, a platform for buying and selling thrift and handmade products. The schema is designed to manage customers, products, variants, stock, orders, payments, and shipping efficiently.

Entities

1. Customer
Represents users of the platform.
Attribute	Type	Constraints	Description
customer_id	int	PK	Unique ID for each customer
customer_name	varchar(100)	NOT NULL	Name of the customer
phone_number	varchar(15)	UNIQUE	Customer’s phone number
email	varchar(100)	UNIQUE	Customer email
address	text	-	Shipping or billing address
created_at	timestamp	-	Account creation date
insta_handle	varchar(50)	UNIQUE, NOT NULL	Instagram handle of the customer


2. Product
Represents products listed for sale.
Attribute	Type	Constraints	Description
product_id	int	PK	Unique ID for each product
product_name	varchar(100)	NOT NULL	Product name
description	text	-	Product description
category	varchar(50)	NOT NULL	Product category
product_type	varchar(20)	NOT NULL	'thrift' or 'handmade'
is_unique	boolean	DEFAULT false	Indicates if product is unique (thrift items are unique)
condition	varchar(50)	-	Product condition (e.g., new, used)
sku	varchar(50)	UNIQUE	Stock Keeping Unit
brand	varchar(50)	-	Brand name if applicable
created_at	timestamp	-	Product creation date
status	varchar(20)	-	Availability status

Business Rules:

If product_type = 'thrift' → is_unique = true
If product_type = 'thrift' → stock_quantity = 1


3. Product_Variants
Represents different variations of a product (size, color, etc.)
Attribute	Type	Constraints	Description
variant_id	int	PK	Unique ID for variant
product_id	int	FK → Product	Parent product
size	varchar(20)	-	Variant size
color	varchar(30)	-	Variant color
sku	varchar(50)	UNIQUE	Unique SKU for the variant
price	decimal	-	Price of the variant


4. Product_Images
Stores images for each product.
Attribute	Type	Constraints	Description
image_id	int	PK	Unique image ID
product_id	int	FK → Product	Linked product
image_url	text	NOT NULL	URL of the image
is_primary	boolean	DEFAULT false	Marks primary image


5. Stock
Tracks stock information per product variant.
Attribute	Type	Constraints	Description
stock_id	int	PK	Unique stock record
variant_id	int	FK → Product_Variants	Variant linked
stock_quantity	int	NOT NULL	Quantity available
reserved_quantity	int	DEFAULT 0	Quantity reserved for orders
low_stock_threshold	int	-	Alert threshold
created_at	timestamp	-	Record creation date
last_updated	timestamp	-	Last update timestamp



6. Orders
Tracks customer orders.
Attribute	Type	Constraints	Description
order_id	int	PK	Unique order ID
customer_id	int	FK → Customer	Customer placing the order
order_type	varchar(50)	-	Optional type of order
order_date	timestamp	-	Order creation date
total_amount	decimal	-	Total order amount
order_status	varchar(20)	-	Status of the order
created_at	timestamp	-	Record creation date
updated_at	timestamp	-	Last update


7. Order_Details
Stores individual items in an order.
Attribute	Type	Constraints	Description
order_item_id	int	PK	Unique ID for order line
order_id	int	FK → Orders	Parent order
variant_id	int	FK → Product_Variants	Purchased variant
quantity	int	NOT NULL	Quantity ordered
unit_price	decimal	NOT NULL	Price per unit


9. Payments
Stores payment information for orders.
Attribute	Type	Constraints	Description
payment_id	int	PK	Unique payment ID
order_id	int	FK → Orders	Linked order
payment_method	varchar(50)	-	e.g., card, UPI
payment_status	varchar(20)	-	Completed, pending, failed
transaction_ref	varchar(100)	-	Payment reference
payment_date	timestamp	-	Date of payment
currency_code	varchar(3)	-	Currency (e.g., USD, INR)


9. Shipping
Tracks shipping information for orders.
Attribute	Type	Constraints	Description
shipping_id	int	PK	Unique shipping ID
order_id	int	FK → Orders	Linked order
address	text	NOT NULL	Delivery address
tracking_number	varchar(100)	-	Courier tracking ID
courier_service	varchar(50)	-	Name of courier
shipping_status	varchar(20)	-	Status of shipment
shipping_date	timestamp	-	Date shipped
shipping_cost	decimal(10,2)	NOT NULL	Shipping fee
shipping_tax	decimal	-	Tax applied

Relationships
Customer → Orders: One customer can place many orders (1..*)
Orders → Order_Details: One order can contain many products (1..*)
Product → Product_Variants: One product can have many variants (1..*)
Product → Product_Images: One product can have many images (1..*)
Product_Variants → Stock: One variant has one stock record (1..1)
Orders → Payments / Shipping: One order can have one payment and one shipping record (1..1)


Business Rules
Thrift items are unique:
product_type = 'thrift' → is_unique = true
product_type = 'thrift' → stock_quantity = 1
insta_handle for customers is unique.
SKU values are unique across products and variants.
