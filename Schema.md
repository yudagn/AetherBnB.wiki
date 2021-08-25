# Postgres Database Schema

## `Users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `bio`             | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

  - index on `email, unique: true`
  - index on `name`
  - index on `session_token, unique: true`

## `Bookings`

| column name    | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `start_date`  | datetime  | not null                       |
| `end_date`    | datetime  | not null                       |
| `num_guests`  | integer   | not null                       |
| `guest_id`    | integer   | not null, indexed, foreign key |
| `listing_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `Listings`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    | not null                       |
| `host_id`     | integer   | not null, indexed, foreign key |
| `address`     | string    | not null                       |
| `latitute`    | float     | not null                       |
| `longitude`   | float     | not null                       |
| `price`       | float     | not null                       |
| `created_at`  | datetime  | not_null                       |
| `updated_at`  | datetime  | not null                       |

## `Reviews`

| clumn name  | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| start_date  | datetime  | not null                       |
| end_date    | datetime  | not null                       |
| num_guests  | integer   | not null                       |
| guest_id    | integer   | not null, indexed, foreign key |
| listing_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |