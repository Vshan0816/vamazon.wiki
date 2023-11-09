# Backend Routes

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information 
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - gets all products listings information
+ `GET /api/products/:id` - gets the information specific to that product

### `reviews` 
+ `GET /api/products/:product_id/reviews` - gets the reviews associated with a product
+ `POST /api/users/user_id/reviews` - create a review
+ `PATCH /api/users/user_id/reviews/:id` - edit a review
+ `DELETE /api/users/user_id/reviews/:id` - delete a review

### `cart_items`
+ `GET /api/users/:user_id/cart_items` - gets the cart of a user
+ `POST /api/users/:user_id/cart_items` - add a product to the cart
+ `PATCH /api/users/:user_id/cart_items/:id` - edit a quantity of a product of a cart
+ `DELETE /api/users/:user_id/cart_items/:id` - remove a cart item from the user's cart

### `orders`
+ `GET /api/users/:user_id/orders` - gets the orders of a user
+ `POST /api/users/:user_id/orders` - add a order to the user


