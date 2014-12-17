##Overview##
PurchasesComponent is gets wired into the system so a user's cart will follow them through multiple visits and as they log in. And it keeps the cart display and item count available at all stages of logic and rendering. This is all automagical once you've done a few setup steps.

PurchasesComponent also manages the CRUD processes for CartItems. It can handle items of widely varying complexity as will be described.

##Model overview##
Cart Model - [partial specification](Cart-Model)

Cart is an alias for the ```orders``` table. The plan is to make Cart a **state** of an order record.

CartItem Model - [partial specification](CartItem-Model)

Supplement Model - [partial specification](Supplement-Model)

Product types would be distinguished by the the form data that describes the product. 