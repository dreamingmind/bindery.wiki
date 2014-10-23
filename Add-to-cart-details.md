[Back to Cart](Shopping-Cart)

Add to cart passes the post data to PurchasedProductFactory() which analyses it to determine which variation of product is being worked on.

Product variants have vastly different data structures and require the resulting concrete Product instantiations to translate them into the Cart table.

When the concrete Product writes the Cart record it also:
* Records the type product in `Cart`.`type`
* Stores the original post data in a linked Supplements record

The `type` field allows re-instantiation of the concrete Product utility for later processing and also cues the instantiation of a Helper suited to the type of product.
