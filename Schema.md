# Postgres Database Schema

## `Users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `bio`             | text      |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

  - index on `email, unique: true`
  - index on `first_name, last_name`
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
| `price`       | float     | not null                       |   
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

  - `guest_id` references `Users`
  - `listing_id` references `Listings`
  - index on `guest_id`
  - index on 'listing_id'

## `Listings`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    | not null                       |
| `host_id`     | integer   | not null, indexed, foreign key |
| `address`     | string    | not null                       |
| `state`       | string    | not null                       |
| `city`        | string    | not null                       |
| `zip_code`    | integer   | not null                       |
| `num_beds`    | integer   | not null                       |
| `latitute`    | float     | not null                       |
| `longitude`   | float     | not null                       |
| `price`       | integer   | not null                       |
| `created_at`  | datetime  | not_null                       |
| `updated_at`  | datetime  | not null                       |

  - `host_id` references `Users`
  - index on `host_id`
  - `listing` has a `rating`

## `Reviews`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `body`          | text      | not null                       |
| `rating`        | float     | not null                       |
| `guest_id`      | integer   | not null, indexed, foreign key |
| `listing_id`    | integer   | not null, indexed, foreign key |
| `cleanliness`   | integer   | not null                       |
| `communication` | integer   | not null                       |
| `check_in`      | integer   | not null                       |
| `accuracy`      | integer   | not null                       |
| `location`      | integer   | not null                       |
| `value`         | integer   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

  - `guest_id` references `Users`
  - `listing_id` references `Listings`
  - index on `guest_id`
  - index on `listing_id`
  - rating is an average out of 5 stars of `cleanliness, communication, check_in, accuracy, location` and `value`

# `Bonus` -- `Amenities`