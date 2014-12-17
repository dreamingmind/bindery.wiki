##Overview##
PurchasesComponent is gets wired into the system so a user's cart will follow them through multiple visits and as they log in. And it keeps the cart display and item count available at all stages of logic and rendering. This is all automagical once you've done a few setup steps.

PurchasesComponent also manages the CRUD processes for CartItems. It can handle items of widely varying complexity as will be described.

##Model overview##
Cart Model - partial specification
```
CREATE TABLE `carts` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `number` varchar(9) DEFAULT '' COMMENT 'order number 1403-ACCD like amp',
  `user_id` int(11) DEFAULT NULL COMMENT 'user who ordered',
  `session_id` varchar(50) DEFAULT NULL,
  `ship_id` int(11) DEFAULT NULL COMMENT 'address this was shipped to',
  `bill_id` int(11) DEFAULT NULL COMMENT 'address this was billed to',
  `transaction_id` varchar(128) DEFAULT '' COMMENT 'paypal or others may have a transaction #. assoc data can go to supplements',
  `tracking_number` varchar(128) DEFAULT NULL COMMENT 'shipper''s tracking number',
  `carrier` varchar(50) DEFAULT 'USPS' COMMENT 'shippment carrier',
  `method` varchar(50) DEFAULT 'Prioity' COMMENT 'shippment method',
  `state` varchar(50) DEFAULT '',
  `invoice_number` varchar(20) DEFAULT '' COMMENT 'probably my qb invoice? but possibly a paypal inv? we can link invoice-belongsTo-orders if necessary',
  `name` varchar(128) DEFAULT NULL COMMENT 'customer name',
  `phone` varchar(20) DEFAULT NULL COMMENT 'contact number for shipping/order',
  `email` varchar(128) DEFAULT NULL COMMENT 'contact email for order'
)
hasMany CartItems
```
CartItems Model - partial specification
``` 
CREATE TABLE `order_items` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `order_id` int(11) unsigned DEFAULT NULL,
  `user_id` int(11) DEFAULT NULL,
  `image_id` varchar(36) DEFAULT NULL,
  `product_name` varchar(200) DEFAULT NULL COMMENT 'the product name',
  `price` float DEFAULT NULL COMMENT 'the price of a single unit',
  `quantity` int(11) DEFAULT NULL COMMENT 'how many are being ordered',
  `type` varchar(100) DEFAULT NULL COMMENT 'type names the helper and product utility to use for this entry',
  `product_code` varchar(36) DEFAULT NULL COMMENT 'product code for the product (link to QuickBooks items)',
  `blurb` text COMMENT 'text describing the product (markdown ok)',
  `options` text COMMENT 'text specifying options chosen for the product (markdown ok)'
)
hasOne Supplement
```
Product types would be distinguished by the the form data that describes the product. 