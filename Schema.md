# Database Schema
## [Restaurants](#Restaurants) 
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | string    | not null, indexed, unique |
| street_address | string    | not null, indexed         |
| city           | string    | not null, indexed         |
| state          | string    | not null, indexed         |
| zip_code       | integer   | not null, indexed         |

### Tables
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| capacity    | integer   | not null, indexed     |

### Times
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| start_time  | integer   | not null, indexed     |
| table_id    | integer   | not null              |

### Reservations
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| time_id     | integer   | not null              |
| table_id    | integer   | not null              |
| user_id     | integer   | not null              |

### Users
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, indexed, unique |
| email       | string    | not null, unique          |