# Work in Progress - to be completed...

## Auth Routes

### Universal - hits every route

Authentication check.

### Login

This route logs the user in and sets them as the current user.

### Logout

Deletes the user's current session, logging them out and reverting the current user to null.

### Signup

Creates a new user instance using the form data passed to it from the front end and logs them in.
This route also creates a new wishlist instance and cart instance linking, and linking them with the newly created user instance.

### Error Handling

Triggers for any unauthorized attempted access to routes that are authorization protected.


## User Routes

### Get All Users

* Login Required
Gathers all users in the database

### Get Current User

* Login Required
Gathers the currently signed-in user's stored information.

### Delete Current User

* Login Required
Fully deletes the user's account from the database.


### Edit User

* Login Required
Edit the current user's account details
- Currently only allows for bare minimum edits to the user's account
- Coming soon => Ability to change password


## Product Routes

### Get All Products

Gathers all products in the database
Method: GET
function name = get_all

### Get Current User's Products

Gathers only the products with the seller_id matching the currently signed-in user's ID.
Method: GET
function name = user_products

### Get A Product

Gets a specific product based on the product ID.
Method: GET
function name = specific_product

### Create Product

* Login Required
Creates a new product instance with form data passed to it from the front end.
Method: POST
function name = create_prod

### Delete Product

* Login Required
Deletes a product instance by its id.
Method: DELETE
function name = delete_product

### Edit Product

* Login Required
Applies changes to product details based on form data passed to it from the front end.
Method: PUT
function name = edit_product

### Remove Product Images

* Login Required
Removes specified images from a product instance by the product's id.
Method: DELETE
function name = removes_images

### Add Product Images

* Login Required
Adds images to a product instance by the product's id.
Method: POST
function name = add_images


## Wishlist Routes

### Get All Wishlist Items

* Login Required
Gets all products in the current user's wishlist.
Method: GET
function name = all_wishlist

### Add Product to Wishlist

* Login Required
Adds product specified by its id to the current user's wishlist.
Method: POST
function name = new_wishlist

### Remove Item from Wishlist

* Login Required
Removes product by its id from the current user's wishlist.
Method: DELETE
function name = delete_wishlist