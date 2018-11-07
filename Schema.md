## Database Schema

### USERS

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| name     | string       | not null       |
| email     | string       | not null, indexed, unique       |
| booking_id    | integer       | not null, indexed, foreign key       |
| review_id    | integer       | not null, indexed, foreign key       |
| password_digest     | string       | not null      |
| session_token     | string       | not null, indexed, unique       |
| created_at     | datetime       | not null       |
| updated_at     | datetime       | not null     |

### PROPERTIES

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| location     | string       | not null       |
| description     | string       | not null      |
| photo_url    | string       | not null      |
| host    | string       | not null      |
| price     | integer       | not null      |
| rating     | integer       | not null      |
| booking_id     | integer       | not null, indexed, foreign_key       |
| review_id     | string       | not null, indexed, foreign_key       |
| created_at     | datetime       | not null       |
| updated_at     | datetime       | not null     |

*Not sure if I need a separate table for photos.

### REVIEWS

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| property_id   | integer     | not null, indexed, foreign_key     |
| user_id     | integer       | not null, indexed, foreign_key       |
| body     | string       | not null      |
| rating    | integer       | not null      |
| created_at     | datetime       | not null       |
| updated_at     | datetime       | not null     |


### BOOKINGS

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| user_id     | integer       | not null, indexed, foreign_key       |
| property_id     | integer       | not null, indexed, foreign_key      |
| check_in    | date       | not null      |
| check_out    | date       | not null      |
| num_people     | integer       | not null      |
| created_at     | datetime       | not null       |
| updated_at     | datetime       | not null     |
