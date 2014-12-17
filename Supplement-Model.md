[Purchases Component](PurchasesComponent)
```
CREATE TABLE `supplements` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `type` varchar(100) DEFAULT '' COMMENT 'what kind of data is contained',
  `data` text COMMENT 'serialized array data',
  `order_item_id` int(11) DEFAULT NULL
)
```
