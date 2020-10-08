# **Backend Routes**

## HTML 
`GET / StaticPagesController#root`

## API End Points

### `users` 
* `GET /api/users `-returns users information. 
* `POST /api/users`- Sign Up

### `session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out

### `products `
* `GET /api/products` -returns all products
* `GET /api/products/:id` -returns a product

### `reviews`
* `POST /api/products/:product_id/reviews` -review a specific product
* `DELETE /api/products/:product_id/reviews` -delete review

### `shopping_cart`
* `POST /api/products/:product_id/shopping_cart` -Add product to shopping cart
* `PATCH /api/products/:product_id/shopping_cart` -Edit product at shopping cart
* `DELETE /api/products/:product_id/shopping_cart` -Remove product from shopping cart