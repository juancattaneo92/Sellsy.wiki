## users
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
|  id          |       integer      |  not null, primary key   |
| email| string | not null, indexed, unique |
| password_digest | string | not nul |
| session_token | string | not null, indexed, unique  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## products
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
| id | integer |  not null, primary key  |
| title | string | not null |
| description | text | not null |
| price | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## reviews
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  id          |       integer      |  not null, primary key   |
| body | text  |  not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## rating
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  id          |       integer      |  not null, primary key   |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## shoppingCart
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  id          |       integer      |  not null, primary key   |
| created_at | datetime | not null |
| updated_at | datetime | not null |
