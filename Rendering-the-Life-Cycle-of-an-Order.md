##Overview
##Helpers
There are currently two families of Helpers that operate on orders and their parts. One of them focuses on rendering Items and dealing with the different types of items. The other focuses on rendering different Order States. They rely on different types of abstraction.

There is also an alternate View class that overrides View->element() during the Cart state.
- **PurchasedProductHelper**<br />
Renders CartItems. Cart items are made from vastly different source products. Some have no user-selectable options, some are full of individually selectable options. This helper can handle all the general rendering the types share and can instantiate additional type-specific helpers and use them where type-variant handling is necessary.<br />
The parent class still carries the full interface for helper calls. When necessary, the parent helper will load a more specific helper and delegate rendering tasks to it: 
```php
    // View/Helper/PurchasedProductHelper.php
	public function editItemTool($item) {
		$helper = "{$item['CartItem']['type']}Product";
		$concrete = $this->_View->Helpers->load($helper);;
		return $concrete->editItemTool($item);
	}
```
- TODO : PurchasedProductHelper
    - Make an abstract base class to insure the type-specific helpers conform to the same interface
    - Create a method that can discover the type of cart item. This will get specific implementation code like line 3 above out isolated in one place. Or make the argument a string that is the Type?
- **CartHelper**<br />
This should probably be refactored as OrderHelper<br />
Orders may appear on the same UI when they are in different states. For example, the same form is used for a pre-spec'd Custom product that can be added to the Shopping Cart and for an existing cart item that has been brought up for further editing.<br />
In both cases $this->Cart is the helper called to render the Submit button. But a different helper will be installed under this alias in each case. The controller action that prepares the page will also prepare the correct helper to handle rendering at this Order State.
```php
    //Controllers/CatalogsController.php
    public function editCatalogItem($id, $pname) {
        $this->helpers['Cart'] = array('className' => 'CartEditEntry');
        ...
```
- TODO : CartHelper
    - Switch to Order helper alias?
- **View Class**<br />
CartEditView takes additional steps when rendering product purchase forms to insure they are populated with existing data when the user has requested to edit an existing cart item. 
The save view will probably help when pre-spec'd product data is available to populate the form.
An AppController method has been created to swap in different View classes. It can be called from any controller action:
```php
    public function editCatalogItem($id, $pname) {
        ...
        $this->viewClassOverride('CartEditView');
        ....
```

		

