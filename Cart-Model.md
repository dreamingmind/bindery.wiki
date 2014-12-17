See: [Purchases Component](PurchasesComponent)

Cart is a Model alias for the orders table
```sql
CREATE TABLE `orders` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `number` varchar(9) DEFAULT '' COMMENT 'order number 1403-ACCD like amp',
  `user_id` int(11) DEFAULT NULL COMMENT 'user who ordered',
  `session_id` varchar(50) DEFAULT NULL,
  `ship_id` int(11) DEFAULT NULL COMMENT 'address this was shipped to',
  `bill_id` int(11) DEFAULT NULL COMMENT 'address this was billed to',
  `transaction_id` varchar(128) DEFAULT '' COMMENT 'paypal or others may have a transaction #. assoc data can go to supplements',
  # tracking_number, carrier, and method should go to a ship table probably
  `tracking_number` varchar(128) DEFAULT NULL COMMENT 'shipper''s tracking number',
  `carrier` varchar(50) DEFAULT 'USPS' COMMENT 'shippment carrier',
  `method` varchar(50) DEFAULT 'Prioity' COMMENT 'shippment method',
  `state` varchar(50) DEFAULT '' COMMENT 'order record state',
  `invoice_number` varchar(20) DEFAULT '' COMMENT 'probably my qb invoice? but possibly a paypal inv? we can link invoice-belongsTo-orders if necessary',
  `name` varchar(128) DEFAULT NULL COMMENT 'customer name',
  `phone` varchar(20) DEFAULT NULL COMMENT 'contact number for shipping/order',
  `email` varchar(128) DEFAULT NULL COMMENT 'contact email for order'
)
hasMany CartItems
```