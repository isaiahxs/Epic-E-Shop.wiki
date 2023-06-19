 # **Schema Diagram**

![image](https://github.com/isaiahxs/Epic-E-Shop/assets/107521578/bfb9d204-25e1-46ac-b93f-14ec6e749746)


## `users`

| column name | data type | details |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique         |
| email       | string    | not null, unique |
| password    | string    | not null |
| vbucks      | integer   |                           |
| profileImage| string    |                           |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `items`

| column name | data type | details |
|-------------|-----------|-----------------------|
| id          | string    | not null, primary key |
| item_id     | string    | not null, unique      |
| name        | string    | not null              |
| price       | string    | not null              |
| images      | json      | not null              |
| rarity      | string    | not null              |
| type        | string    | not null              |
| slug        | string    | not null              |
| readableType| string    | not null              |
| description | string    | not null              |

## `cart`

| column name   | data type | details |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| item_id       | string    | not null, foreign key |
| quantity      | integer   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

- `user_id` references `users` table
- `item_id` references `items` table

## `wishlist`

| column name   | data type | details |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| item_id       | string    | not null, foreign key |
| priority      | integer   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

- `user_id` references `users` table
- `item_id` references `items` table

## `reminders`

| column name   | data type | details |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| item_id       | string    | not null, foreign key |
| reminder_time | datetime  | not null              |
| duration      | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

- `user_id` references `users` table
- `item_id` references `items` table

## `comments`

| column name   | data type | details |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| item_id       | string    | not null, foreign key |
| text          | text      | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

- `user_id` references `users` table
- `item_id` references `items` table

## `likes`

| column name   | data type | details |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| item_id       | string    | not null, foreign key |
| value         | boolean   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

- `user_id` references `users` table
- `item_id` references `items` table

## `shop_sections`

| column name   | data type | details |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| displayName   | string    | not null              |
| key           | string    | not null              |
| priority      | integer   | not null              |

## `section_items`

| column name   | data type | details |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| shop_section_id| integer | not null, foreign key |
| item_id       | string    | not null, foreign key |

- `shop_section_id` references `shop_sections` table
- `item_id` references `items` table