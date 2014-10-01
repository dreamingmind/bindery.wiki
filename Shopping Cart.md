For the short term I can let an exit from the site with an existing cart, orphan the cart. Ideally I'd save a cookie so the cart could restore later. More work to manage cookies too though, but don't know how much.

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