Spec'd products may be stored in various tables, depending on the use-context.
* OrderItem - _items ordered in the past may be edited/Re-ordered_ (**ReO**)
* Cart - _items in the Cart may be edited_ (**C**)
* WishList - _items in the WishList may be edited/ordered_ (**WL**)
* PreSpec - _items that have been PreSpecd and shown in an article can be edited/ordered_ (**PS**)

Here are the fields and the tables that would use them
<table>
<tr><td>Field</td>			<td>Cart</td><td>ReOrder</td><td>WishList</td><td>PreSpec'd</td><td>Notes</td></tr>

<tr><td>id</td>				<td>C</td>	<td>ReO</td>	<td>WL</td>	<td>PS</td>
<td></td></tr>

<tr><td>product_code</td>	<td>C</td>	<td>ReO</td>	<td>WL</td>	<td>PS</td>
<td>Match to the QuickBooks item code</td></tr>

<tr><td>product_name</td>	<td>C</td>	<td>ReO</td>	<td>WL</td>	<td>PS</td>
<td>The primary name of the item</td></tr>

<tr><td>type</td>			<td>C</td>	<td>ReO</td>	<td>WL</td>	<td>PS</td>
<td>to identify and make concrete helpers/utitlities</td></tr>

<tr><td>_data_</td>			<td>*C</td>	<td>*ReO</td>	<td>*WL</td>	<td>*PS</td>
<td>* serialize data for a specification form<br />stored in Supplement (hasMany(Supplement)</td></tr>

<tr><td>price</td>			<td>C</td>	<td>ReO</td>	<td> </td>	<td> </td>
<td>cost of a single unit</td></tr>

<tr><td>quantity</td>		<td>C</td>	<td>ReO</td>	<td> </td>	<td> </td>
<td>number ordered or on order</td></tr>

<tr><td>_total_</td>		<td>C</td>	<td>ReO</td>	<td> </td>	<td> </td>
<td>virtual field = price*quantity</td></tr>

<tr><td>order_id</td>		<td>C</td>	<td>ReO</td>	<td> </td>	<td> </td>
<td>order is a collection record</td></tr>

<tr><td>user_id</td>		<td>C</td>	<td>ReO</td>	<td>WL</td>	<td> </td>
<td></td></tr>

<tr><td>session_id</td>		<td>C</td>	<td>ReO</td>		<td> </td>	<td></td>
<td> if the user is not logged in</td></tr>

<tr><td>collection_id</td>	<td> </td>	<td>ReO</td>	<td> </td>	<td>PS</td>
<td>link the item to an article</td></tr>

<tr><td>content_id</td>		<td> </td>	<td>ReO</td>	<td> </td>	<td>PS</td>
<td>link the item to a single content record</td></tr>

<tr><td>image_id</td>		<td> </td>	<td>ReO</td>	<td> </td>	<td>PS</td>
<td>link the item to a single image<br />(and through it to multiple content)</td></tr>

</table>
The plan to link to collection/content/image resolves the long standing problem of how to automate the inclusion of purchase buttons into the site content. Yahoo!!

Any of these can be linked as an orderable or editable item.

Admins should be able to edit in place (to keep content correct)

Others can order, then edit their cart items. Once an item becomes an OrderLine, it can't be edited by the user (but can by the admin)

links will be /contents/edit_item/`source`/`id`

The helper should know what model source it pulled the item from, and so, can make the link.

<pre>
                  Process
          ----------------------
        catalogs->edit_item(source, id)
                     |
              switch on source
                     |
             init source model
           setup layout and view
                     |
               load item data
                     |
use type to make new concrete productUtility
                     |
 ajax or page render of populated edit form
    with aid of concrete productHelper
</pre>