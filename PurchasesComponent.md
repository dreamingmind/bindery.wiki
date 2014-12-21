##Overview##
PurchasesComponent is gets wired into the system so a user's cart will follow them through multiple visits and as they log in. And it keeps the cart display and item count available at all stages of logic and rendering. This is all automagical once you've done a few setup steps.

PurchasesComponent also manages the CRUD processes for CartItems. It can handle items of widely varying complexity as will be described.

##Cart Item Handling##
###Add to cart and Edit a purchased product###
When items are added to the cart, the Component passes the Posted data from the request to the PurchasedProductFactory. The Factory examines the posted data and instantiates the correct concrete Product Utility for management of the request.

[Add to cart](Add-to-cart-details)

The Product Utility will parse the data into a Cart record and link the source data to that record as a Supplement record.

Planned: Add to cart will be able to detect an edit and re-save a cart record (probably by detection of a cart id in the posted data)

###Update Quantity###
Planned: The supplement data will be retrieved, modified and the edited cart record re-saved

###Remove Cart Item###
[Remove cart item](Remove-cart-item)

##Model overview##
**Cart Model** - [partial specification](Cart-Model)

Cart is an alias for the ```orders``` table. The plan is to make Cart a **state** of an order record. Cart serves mostly as a link pool to other tables that detail an order, and a collector for order line items (CartItem).

**CartItem Model** - [partial specification](CartItem-Model)

CartItem is an alias for ```order_items```. It contains synthesized text that fully describes the ordered item. It also contains price per unit and quantity ordered. It provides the standardized record for all types of products. 
The text data stored here is synthesized from the form data stored in the attached Supplement record.

```CartItem.type``` names the type of product that's stored in the Supplement record. The ```type``` field guides instantiation of the proper concrete utility or helper to process this product. The concrete product utility is responsible for generating the text stored in CartItem from the data provided in ```Supplement.data```

**Supplement Model** - [partial specification](Supplement-Model)

Supplement contains the serialized form data that fully describes the product specifications ```Supplement.data```. 

Product types would be distinguished by the the form data that describes the product. 