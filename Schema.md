# **Postgress Database Schema**
***
### `users`
***
| Column            | Type     | Details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `email`           | string   | not null, indexed, unique |
| `name`            | string   | not null                  |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |
* index on email, unique: true
* index on session_token, unique: true

### `stores`
***
| Column        | Type     | Details                        |
|---------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `name`        | string   | not null, indexed              |
| `description` | string   | not null                       |
| `num_sales`   | integer  |                                |
| `owner_id`    | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |
* owner id references User
* index on owner_id, unique: true

### `products`
***
| Column        | Type     | Details                        |
|---------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `name`        | string   | not null, indexed              |
| `description` | string   | not null                       |
| `price`       | integer  | not null                       |
| `store_id`    | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |
* index on name
* store_id references store
* index on store_id,

### `carts`
***
| Column       | Type     | Details                            |
|--------------|----------|------------------------------------|
| `id`         | integer  | not null, primary key              |
| `user_id`    | integer  | not null, indexed, foreign key     |
| `created_at` | datetime | not null                           |
| `updated_at` | datetime | not null                           |
* user_id references user
* index on user_id

### `cart_items`
***
| Column       | Type     | Details                        |
|--------------|----------|--------------------------------|
| `id`         | integer  | not null, primary key          |
| `cart_id`    | integer  | not null, indexed, foreign key |
| `product_id` | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null                       |
| `updated_at` | datetime | not null                       |
* cart_id references Cart
* index on cart_id
* product_id references Product
* index on product_id

### `reviews`
***
| Column       | Type     | Details                        |
|--------------|----------|--------------------------------|
| `id`         | integer  | not null, primary key          |
| `body`       | string   | not null                       |
| `rating`     | integer  | not null                       |
| `user_id`    | integer  | not null, indexed, foreign key |
| `product_id` | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null                       |
| `updated_at` | datetime | not null                       |
* user_id references User
* index on user_id
* product_id references Product
* index on product_id


