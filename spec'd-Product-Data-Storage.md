Spec'd products may be stored in various tables, depending on the use-context.
* OrderItem - _items ordered in the past may be edited/_**R**_e-ordered_
* Cart - _items in the_ **C**_art may be edited_
* WishList - _items in the_ **W**_ishList may be edited/ordered_
* PreSpec - _items that have been_ **P**_reSpecd and shown in an article can be edited/ordered_

Here are the fields and the tables that would use them
<pre>
| Field                 | R | C | W | P |
-----------------------------------------
| id                    | * | * | * | * |
| product_code          | * | * | * | * |
| product_name          | * | * | * | * |
| price                 | * | * | * | * |
| quantity              | * | * | * | * |
| type                  | * | * | * | * |
| form_data             | * |   | * | * |
| order_id              | * |   |   |   |
| user_id               | * | * | * |   |
| session_id            |   | * |   |   |
| collection_id         | * |   |   | * |
| content_id            | * |   |   | * |
-----------------------------------------
</pre>