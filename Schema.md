## Database Schema

### ```USERS```

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| name     | string       | not null       |
| email     | string       | not null, indexed, unique       |
| image_url     | string       | not null      |
| password_digest     | string       | not null      |
| session_token     | string       | not null, indexed, unique       |
| created_at     | datetime       | not null       |
| updated_at     | datetime       | not null     |

* index on email, unique: true
* index on session_token, unique: true

### ```PROPERTIES```

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| city     | string       | not null       |
| state     | string       | not null       |
| zip     | integer       | not null       |
| address     | string       | not null       |
| description     | string       | not null      |
| host_id    | integer       | not null, indexed, foreign_key      |
| price     | integer       | not null      |
| longitude     | integer       | not null      |
| latitude     | integer       | not null      |
| wifi     | boolean       | not null, default: false      |
| cable_tv     | boolean       | not null, default: false      |
| washer     | boolean       | not null, default: false      |
| kitchen     | boolean       | not null, default: false      |
| breakfast     | boolean       | not null, default: false      |
| created_at     | datetime       | not null       |
| updated_at     | datetime       | not null     |

* host_id references users
* index on host_id

### ```REVIEWS```

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| property_id   | integer     | not null, indexed, foreign_key     |
| user_id     | integer       | not null, indexed, foreign_key       |
| body     | string       | not null      |
| rating    | integer       | not null      |
| created_at     | datetime       | not null       |
| updated_at     | datetime       | not null     |

* property_id references properties
* user_id references users
* index on property_id
* index on user_id


### ```BOOKINGS```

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

* user_id references users
* property_id references properties
* index on user_id
* index on property_id

### ```PHOTOS```

| column name | data type | details |
| :---         |     :---:      | :--- |
| id   | integer     | not null, primary key     |
| property_id     | integer       | not null, indexed, foreign_key      |
| photo_url    | string       | not null      |
| caption    | string       | not null      |

* property_id references properties
* index on property_id

