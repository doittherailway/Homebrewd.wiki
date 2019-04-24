`# **Users**`
| Column Name      | Data Type | Details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `first_name`     | string    | not null                  |
| `last_name`      | string    | not null                  |
| `email`          | string    | not null                  |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* index on username, unique: true
* index on session_token, unique: true
* _potentially add more fields to match signup on Untappd (eg birthday, location etc)_