# Users 
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| password_digest | string    | not null                  |
| birth_month     | integer   | not null                  |
| birth_day       | integer   | not null                  |
| birth_year      | integer   | not null                  |
| session_token   | integer   | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

validations: cannot contain name or email address, at least 8 characters, contains number or symbol

# Listings 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| host_id     | integer   | not null, indexed     |
| description | string    | not null              |
| title       | string    | not null              |
| price       | integer   | not null              |
| max_guests  | integer   | not null              |
| amenities   | text      | not null              |
| location    | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* amenities - serialized to store object 
* location - serialized to store object 
# Reviews 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| listing_id  | integer   | not null, foreign key |
| body        | string    | not null              |
| updated_at  | datetime  | not null              |
| created_at  | datetime  | not null              |
# Rentals 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| listing_id  | integer   | not null, foreign key |
| start_date  | date      | not null              |
| end_date    | date      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |