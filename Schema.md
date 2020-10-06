## **`users`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
|  `id    `      |       integer      |  not null, primary key   |
| `email`| string | not null, indexed, unique |
| `password_digest `| string | not nul |
| `session_token` | string | not null, indexed, unique  |
| `created_at `| datetime | not null |
| `updated_at` | datetime | not null |

## **`products`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
| `id` | integer |  not null, primary key  |
| `title` | string | not null |
| `description` | text | not null |
| `price` | integer | not null |
| `review_id` | integer | not null, indexed, foreign key |
| `rating_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## **`reviews`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`          |       integer      |  not null, primary key   |
| `rating` | integer | not null |
| `body` | text  |  not null |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## **`rating`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`    |   integer  |  not null, primary key  |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## **`shopping_cart`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`  |  integer   |  not null, primary key   |
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
