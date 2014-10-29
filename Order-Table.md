```
CREATE TABLE `orders` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `created` datetime DEFAULT NULL,
  `modified` datetime DEFAULT NULL,
  `number` varchar(9) NOT NULL DEFAULT '' COMMENT 'order number 1403-ACCD like amp',
  `user_id` int(11) DEFAULT NULL COMMENT 'user who ordered',
  `ship_id` int(11) NOT NULL COMMENT 'address this was shipped to',
  `bill_id` int(11) NOT NULL COMMENT 'address this was billed to',
  `transaction_id` varchar(128) NOT NULL DEFAULT '' COMMENT 'paypal or others may have a transaction #. assoc data can go to supplements',
  `state` varchar(50) NOT NULL DEFAULT '' COMMENT 'in case I need to track the progress of an order',
  `cart` tinyint(1) NOT NULL COMMENT 'are the items still in the cart. This header record can gather cart items until the purchase is made.',
  `invoice_number` varchar(20) NOT NULL DEFAULT '' COMMENT 'probably my qb invoice? but possibly a paypal inv? we can link invoice-belongsTo-orders if necessary',
  `phone` varchar(20) DEFAULT NULL COMMENT 'contact number for shipping/order',
  `email` varchar(128) DEFAULT NULL COMMENT 'contact email for order',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;
```