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