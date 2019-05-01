**`users`**

| Column Name      | Data Type | Details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `first_name`     | string    | not null                  |
| `last_name`      | string    | not null                  |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* _potentially add more fields to match signup on Untappd (eg birthday, location etc)_

**`beers`**

| Column Name   | Data Type     | Details                        |
|---------------|---------------|--------------------------------|
| `id`          | integer       | not null, primary key          |
| `name`        | string        | not null, indexed, unique      |
| `brewery_id`  | integer       | not null, indexed, foreign_key |
| `description` | text          | not null                       |
| `beer_type`   | string        | not null                       |
| `abv`         | float/decimal | optional                       |
| `created_at`  | datetime      | not null                       |
| `updated_at`  | datetime      | not null                       |

* index on name, unique
* brewery_id references `breweries`
* index on brewery_id
* _potentially add things like IBU, turn type into its own model and store only category_id here, image?_

**`checkins`**

| Column Name  | Data Type     | Details                        |
|--------------|---------------|--------------------------------|
| `id`         | integer       | not null, primary key          |
| `user_id`    | integer       | not null, indexed, foreign_key |
| `beer_id`    | integer       | not null, indexed, foreign_key |
| `description`| text          | not null                       |
| `rating`     | integer       | not null                       |
| `location`   | string        | optional                       |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |

* index on user_id, beer_id
* user_id references `users`
* beer_id references `beers`
* _optional bonus: add location_id to add Venues_

**`breweries`**

| Column Name   | Data Type | Details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed, unique |
| `description` | text      | not null                  |
| `location`    | string    | optional                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* index on name unique
