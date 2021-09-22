### `Users`
| `column name`     | `data type` | `details `                  |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* 

### `Listings`

|  `column name`  | `data type` |             `details`            |
|:-------------:|:---------:|:------------------------------:|
| id            | integer   | not null, primary key          |
| `creator`       | integer   | not null, indexed, foreign_key |
| purchase      | boolean   | not null                       |
| price         | integer   | not null                       |
| num_bedrooms  | integer   | not null                       |
| num_bathrooms | float     | not null                       |
| street_number | integer   | not null                       |
| street_name   | string    | not null                       |
| city          | string    | not null                       |
| state         | string    | not null                       |
| zipcode       | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* creator_id references users
* index on creator_id

### `Favorite List`
| `column name`  | `data type` | `details`                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, indexed, primary key |
| `listing_id`   | integer   | not null, foreign key          |
| `favoriter_id` | integer   | not null, foreign key          |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* favorite_id references user liking/favoriting the listing
* listing_id references id of listing

### `Tours`
| `column name` | `data type` | `details`                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| `listing_id`  | integer   | not null, foreign key          |
| `tourist_id`  | integer   | not null, foreign key          |
| `agent_id`    | integer   | not null, foreign key          |
| tour_time   | datetime  | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* listing_id refers to the id of a listing
* tourist_id refers to the id of the user who is scheduling the tour and looking to rent or buy
* agent_id refers to the id of the user who created the listing