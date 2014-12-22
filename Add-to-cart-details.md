[Back to Cart](Shopping-Cart)

Add to cart passes the post data to PurchasedProductFactory() which analyses it to determine which variation of product is being worked on.

Product variants have vastly different data structures and require the resulting concrete Product instantiations to translate them into the Cart table.

When the concrete Product writes the Cart record it also:
* Records the type product in `Cart`.`type`
* Stores the original post data in a linked Supplements record

The `type` field allows re-instantiation of the concrete Product utility for later processing and also cues the instantiation of a Helper suited to the type of product.

##Making new purchasable items in the site##
The minimum front-end requirement for making a new purchasable item is a form that includes a button with its click linked to cart.js->addToCart

addToCart will post the form to the PurchasesComponent.

The component will ask the PurchasedProductFactory to analyze the form data and select the proper concrete Product utility to make a Cart entry.

Once the cart entry is generated, the component will return a rendered cart pallet to the javascript for display on the page.

The back-end requirement is to have a case in the factory that can uniquely detect the kind of product your customer is purchasing, and to have a concrete Product utility that can generalize the form that describes the product into a standard Cart record.

![screen shot 2014-12-21 at 6 37 51 pm](https://cloud.githubusercontent.com/assets/1307216/5520739/a17afeda-8940-11e4-8ec3-a3c4d8d6b5f3.png)


![dsc04058](https://cloud.githubusercontent.com/assets/1307216/5360767/9f1f1c3a-7f7b-11e4-863f-f78a8bfcc188.JPG)