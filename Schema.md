USERS:
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
|  id          |       integer      |  not null, primary key   |
| email| string | not null, indexed, unique |
| password_digest | string | not nul |
| session_token | string | not null, indexed, unique  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

PRODUCTS:
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
| id | integer |  not null, primary key  |
| title | string | not null |
| description | text | not null |
| price | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

COMMENTS/REVIEWS:
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  id          |       integer      |  not null, primary key   |
| body | text  |  not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

RATING:
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  id          |       integer      |  not null, primary key   |
| created_at | datetime | not null |
| updated_at | datetime | not null |

SHOPPING CART 
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  id          |       integer      |  not null, primary key   |
| created_at | datetime | not null |
| updated_at | datetime | not null |
