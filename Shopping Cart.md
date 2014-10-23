[Button Inventory](https://github.com/dreamingmind/bindery/wiki/Shopping-Cart:-Button-Inventory)

Working on making this a plugin. Right now, the controller action logic is being minimized by concentrating it into the model. Actual calls are being moved to the Purchases Component.

## Purchase Component and the PurchasedProduct Factory
###Cart maintenance###
The Purchase Component is handling cart maintenance as the User's session and logged in state changes.

###Add to cart and Edit a purchased product###
When items are added to the cart, the Component passes the current Session and the Posted data from the request to the PurchasedProductFactory. The Factory examines the posted data and instantiates the correct concrete Product Utility for management of the request.

The Product Utility will parse the data into a Cart record and link the source data to that record as a Supplement record.

Planned: Add to cart will be able to detect an edit and re-save a cart record (probably by detection of a cart id in the posted data)

###Update Quantity###
Planned: The supplement data will be retrieved, modified and the edited cart record re-saved

## Controller actions
**Cart->save(** _Array item_ **)**
* also handles what appear to be **add** requests

**Cart->exists(** _session = NULL_ **)**
* if NULL, looks for current session as key
* returns boolean

**Cart->move(** _oldSession, newSession_ **)**
* would take care of user logging in after starting a cart or coming back to the site with a cookie

**Cart->retrieve(** _id = 'all'_ **)**
* get one item or the whole cart

**Cart->delete(** _id_ **)**

**Cart->clear(** _session = NULL_ **)**
* Wipe out all the items in the specified cart or the current sessions cart

## Ajax processes
* Add to cart
    * adds an item
    * returns a rendering of the cart with the new item highlighted
    * returns a new badge
* New badge

## Session management
* An guest (non-logged-in user) will be able to shop.
* Their cart items will be keyed to their session
* Their session id will be stored as a cookie
* When a guest logs in 
    * any cart items on their session will be keyed to their user id and will loose the session key
    * Additional cart items keyed to their user id will be included in their cart
* When a guest first arrives on the site,
    * their browser will be checked for a cookie
    * any cart items with a session key matching the cookie will be keyed to their new session

## Helpers
## Views