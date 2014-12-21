![screen shot 2014-12-21 at 12 55 45 pm](https://cloud.githubusercontent.com/assets/1307216/5519584/e6bc0a3c-8910-11e4-8e8a-711585baf4f6.png)

##Changing the baked delete() method to work for ajax calls also##
I like to change the baked delete to work for ajax calls, and that's what this system is expecting. It just takes a slight change to the code.
```php
    // Normal delete code up to this point
    if ($this->CartItem->delete()) {
        $this->Session->setFlash(__('The item was removed from your cart.'), 'f_success');
        // comment this normally baked redirect
        // $this->redirect(array('action' => 'index'));
    } else {
        $this->Session->setFlash(__('The item was not removed from cart. Please try again.'), 'f_error');
    }
    // return to whoever, if this is ajax
    if ($this->request->is('ajax')) {
        return;
    // but regular CRUD does its usual redirect
    } else {
        $this->redirect(array('action' => 'index'));
    }
```
If you don't want this, just change the optional second parameter when you call Purchases->remove() to name a method other than controller->delete().
```php
   //PurchaseComponent->remove() allows you to set your desired delete callback
   public function remove($id, $delete = 'delete') {
      $this->controller->$delete($id);
```