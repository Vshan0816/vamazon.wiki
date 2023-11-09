# Schema
## `users`
| column name     |data type  | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

+ index on username, unique: true
+ index on email, unique: true
+ index on session token, unique: true
+ has many: reviews
+ has many: cart items
+ has many: orders


## `products`
| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| description | text      | not null              |
| category    | string    | not null              |
| price       | float     | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


+ index on name
+ index on category
+ product has many reviews

## `reviews/ratings`
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| body        | text      | not null                       |
| rating      | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on user id
+ index on product id
+ belongs to user
+ belongs to product



## `cart_items`
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| product_id  | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on product id
+ index on user id
+ belongs to user
+ belongs to product

## `orders`
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| cart_item_id| integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on user id
+ index on cart item id
+ belongs to user
+ belongs to cart item