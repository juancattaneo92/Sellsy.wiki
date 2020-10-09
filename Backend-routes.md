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
* `GET /api/products/:id` -returns a product, with its reviews

### `shopping_cart`
* `PATCH /api/products/:product_id/shopping_cart` -Edit product at shopping cart
* `DELETE /api/products/:product_id/shopping_cart` -Remove product from shopping cart