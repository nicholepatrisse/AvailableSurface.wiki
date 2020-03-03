# Database Schema
## `restaurants`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | string    | not null, indexed, unique |
| street_address | string    | not null, indexed         |
| city           | string    | not null, indexed         |
| state          | string    | not null, indexed         |
| price          | integer   | not null                  |
| open_at        | datetime  | not null                  |
| closes_at      | datetime  | not null                  |
| capacity       | integer   | not null                  |
| description    | text      |                           |
| lat            | float     | not null                  |
| lng            | float     | not null                  |
| days_open      | string    | not null                  |
| type           | string    | not null                  |

## `reservations`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| time          | datetime  | not null              |
| user_id       | integer   | not null              |
| party_size    | integer   | not null              |
| occasion      | string    |                       |
| requests      | string    |                       |
| restaurant_id | string    | not null              |

* `user_id` is a foreign key that points to the user who made the reservation
* `restaurant_id` is a foreign key that points to the restaurant

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, unique          |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| phone_number    | string    | not null, unique          |
| display_name    | string    |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed         |

## `ratings`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| overall       | integer   | not null              |
| food          | integer   | not null              |
| ambiance      | integer   | not null              |
| review        | text      |                       |
| author_id     | integer   | not null              |
| restaurant_id | integer   | not null              |

* `author_id` is a foreign key that refers to the user that left the review
* `restaurant_id` is a foreign key that points to the restaurant

## `favorites`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| restaurant_id | integer   | not null              |

* `user_id` is a foreign key that refers to the user who owns the favorite
* `restaurant_id` is a foreign key that points to the restaurant favorited