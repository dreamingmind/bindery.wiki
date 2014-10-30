An Order may gather either OrderLine or Cart records depending on whether the order has been placed.
<table>
<tr><td> `id`</td><td>int(11) unsigned NOT NULL AUTO_INCREMENT`</td><td> COMMENT </td></tr>
<tr><td> `created`</td><td>datetime DEFAULT NULL`</td><td> COMMENT </td></tr>
<tr><td> `modified`</td><td>datetime DEFAULT NULL`</td><td> COMMENT </td></tr>
<tr><td> `number`</td><td>varchar(9) NOT NULL DEFAULT ''`</td><td> COMMENT 'order number 1403-ACCD like amp'</td></tr>
<tr><td> `user_id`</td><td>int(11) DEFAULT NULL`</td><td> COMMENT 'user who ordered'</td></tr>
<tr><td> `bill_id`</td><td>int(11) NOT NULL`</td><td> COMMENT 'address this was billed to'</td></tr>
<tr><td> `transaction_id`</td><td>varchar(128) NOT NULL DEFAULT ''`</td><td> COMMENT 'paypal or others may have a transaction #. assoc data can go to supplements'</td></tr>
<tr><td> `tracking_number`</td><td>varchar(128) NOT NULL DEFAULT ''`</td><td> COMMENT 'shipper's tracking number'</td></tr>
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
  `bill_id` int(11) NOT NULL COMMENT 'address this was billed to',
  `transaction_id` varchar(128) NOT NULL DEFAULT '' COMMENT 'paypal or others may have a transaction #. assoc data can go to supplements',
  `invoice_number` varchar(20) NOT NULL DEFAULT '' COMMENT 'probably my qb invoice? but possibly a paypal inv? we can link invoice-belongsTo-orders if necessary',
  `phone` varchar(20) DEFAULT NULL COMMENT 'contact number for shipping/order',
  `email` varchar(128) DEFAULT NULL COMMENT 'contact email for order',
  `collection_id` int(11) DEFAULT NULL COMMENT 'Automatically start a content collection?',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;
```