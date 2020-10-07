## **`users`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
|  `id    `      |       integer      |  not null, primary key   |
| `email`| string | not null, indexed, unique |
| `password_digest `| string | not nul |
| `session_token` | string | not null, indexed, unique  |
| `created_at `| datetime | not null |
| `updated_at` | datetime | not null |
* index on `email, unique: true`
* index on `ession_token, unique: true`

## **`products`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
| `id` | integer |  not null, primary key, indexed  |
| `title` | string | not null |
| `description` | text | not null |
| `price` | integer | not null |
| `shopping_cart_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `shopping_cart_id` references to `shopping_cart` table
* Shopping cart has many products
* Product belongs to Shopping Cart
* index on `shopping_cart_id`


## **`reviews`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`          |       integer      |  not null, primary key   |
| `rating` | integer | not null |
| `body` | text  |  not null |
| `product_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `product_id` references to `products` table
* Product has many reviews
* Review belongs to a product
* index on `product_id`

* `user_id` references to `users` table
* User has many reviews
* Review belongs to user
* index on `user_id`

## **`shopping_cart`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`  |  integer   |  not null, primary key  |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `quantity` | integer | not null 
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references to `users` table
* User has one shopping cart
* Shopping cart belongs to user
* index on `user_id`

* `product_id` references to `products` table
* Product has one shopping_cart
* Shopping Cart belongs to a product
* index on `product_id`