## **`users`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
|  `id    `      |       integer      |  not null, primary key   |
| `email`| string | not null, indexed, unique |
| `password_digest `| string | not nul |
| `session_token` | string | not null, indexed, unique  |
| `created_at `| datetime | not null |
| `updated_at` | datetime | not null |
* index on email, unique: true
* index on session_token, unique: true

## **`products`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
| `id` | integer |  not null, primary key  |
| `title` | string | not null |
| `description` | text | not null |
| `price` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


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
* user_id references to users table
* user has many reviews
* review belongs to user
* product_id references to products table
* Product has many reviews
* Review belongs to a product


## **`ratings`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`    |   integer  |  not null, primary key  |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* user_id references to users table
* user has many ratings
* rating belongs to user


## **`shopping_cart`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`  |  integer   |  not null, primary key   |
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
