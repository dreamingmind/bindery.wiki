An Order may gather either OrderLine or Cart records depending on whether the order has been placed.
<table>
<tr><td> `id`</td><td>int(11) unsigned NOT NULL AUTO_INCREMENT`</td><td> COMMENT </td></tr>
<tr><td> `created`</td><td>datetime DEFAULT NULL`</td><td> COMMENT </td></tr>
<tr><td> `modified`</td><td>datetime DEFAULT NULL`</td><td> COMMENT </td></tr>
<tr><td> `number`</td><td>varchar(9) NOT NULL DEFAULT ''`</td><td> COMMENT 'order number 1403-ACCD like amp'</td></tr>
<tr><td> `user_id`</td><td>int(11) DEFAULT NULL`</td><td> COMMENT 'user who ordered'</td></tr>
<tr><td> `ship_id`</td><td>int(11) NOT NULL`</td><td> COMMENT 'address this was shipped to'</td></tr>
<tr><td> `bill_id`</td><td>int(11) NOT NULL`</td><td> COMMENT 'address this was billed to'</td></tr>
<tr><td> `transaction_id`</td><td>varchar(128) NOT NULL DEFAULT ''`</td><td> COMMENT 'paypal or others may have a transaction #. assoc data can go to supplements'</td></tr>
<tr><td> `tracking_number`</td><td>varchar(128) NOT NULL DEFAULT ''`</td><td> COMMENT 'shipper's tracking number'</td></tr>
<tr><td> `carrier`</td><td>varchar(50) NOT NULL DEFAULT 'USPS'`</td><td> COMMENT 'shippment carrier' <br />
<tr><td> `method`</td><td>varchar(50) NOT NULL DEFAULT 'Priority'`</td><td> COMMENT 'shippment method' <br />
<tr><td> `state`</td><td>varchar(50) NOT NULL DEFAULT ''`</td><td> COMMENT 'in case I need to track the progress of an order' <br />
cart = the items are still in the cart. This header record can gather cart items until the purchase is made.</td></tr>
<tr><td> `cart`</td><td>tinyint(1) NOT NULL`</td><td> COMMENT ''</td></tr>
<tr><td> `invoice_number`</td><td>varchar(20) NOT NULL DEFAULT ''`</td><td> COMMENT 'probably my qb invoice? but possibly a paypal inv? we can link invoice-belongsTo-orders if necessary'</td></tr>
<tr><td> `phone`</td><td>varchar(20) DEFAULT NULL`</td><td> COMMENT 'contact number for shipping/order'</td></tr>
<tr><td> `email`</td><td>varchar(128) DEFAULT NULL`</td><td> COMMENT 'contact email for order'</td></tr>
<tr><td> `collection_id`</td><td>int(11) DEFAULT NULL`</td><td> COMMENT 'automatically start a content collection?'</td></tr>
</table>
##sql##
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
  `tracking_number` varchar(128) DEFAULT NULL COMMENT 'shipper''s tracking number',
  `carrier` varchar(50) DEFAULT 'USPS' COMMENT 'shippment carrier',
  `method` varchar(50) DEFAULT 'Prioity' COMMENT 'shippment method',
  `state` varchar(50) NOT NULL DEFAULT '' COMMENT 'cart, shipped',
  `invoice_number` varchar(20) NOT NULL DEFAULT '' COMMENT 'probably my qb invoice? but possibly a paypal inv? we can link invoice-belongsTo-orders if necessary',
  `phone` varchar(20) DEFAULT NULL COMMENT 'contact number for shipping/order',
  `email` varchar(128) DEFAULT NULL COMMENT 'contact email for order',
  `collection_id` int(11) DEFAULT NULL COMMENT 'Automatically start a content collection?',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;
```