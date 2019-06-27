## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary_key     |
| `username`       | string    | not null, primary_key     |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `events`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              |
| `date`        | date      | not null, indexed                  |
| `team_id`     | integer   | not null, indexed, foreign_key     |
| `city_id`     | integer   | not null, indexed, foreign_key     |
| `state_id`    | integer   | not null, indexed, foreign_key     |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
* `team_id` references `teams`
* `city_id` references `cities`
* `state_id` references `states`
* index on `date`
* index on `team_id`
* index on `city_id`
* index on `state_id`

## `venues`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              | 
| `name`        | string    | not null                           |
| `city_id`     | integer   | not null, indexed, foreign_key     |
| `state_id`    | integer   | not null, indexed, foreign_key     |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
* `city_id` references `cities`
* `state_id` references `states`
* index on `city_id`
* index on `state_id`

## `cities`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              |
| `name`        | string    | not null                           |
| `state_id`    | integer   | not null, indexed, foreign_key     |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
* `state_id` references `states`
* index on `state_id`

## `states`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary_key |
| `name`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `teams`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              |
| `name`        | string    | not null                           |
| `sport`       | string    | not null                           |
| `city_id`     | integer   | not null, indexed, foreign_key     |
| `state_id`    | integer   | not null, indexed, foreign_key     |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
* `city_id` references `cities`
* `state_id` references `states`
* index on `city_id`
* index on `state_id`

## `tickets`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              |
| `owner_id`    | integer   | not null, indexed, foreign_key     |
| `venue_id`    | integer   | not null, indexed, foreign_key     |
| `event_id`    | integer   | not null, indexed, foreign_key     |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
* `owner_id` references `users`
* `venue_id` references `venues`
* `event_id` references `events`
* index on `owner_id`
* index on `venue_id`
* index on `event_id`