## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary_key     |
| `username`       | string    | not null, unique          |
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
| `home_team_id`| integer   | not null, indexed, foreign_key     |
| `away_team_id`| integer   | not null, indexed, foreign_key     |
| `venue_id`    | integer   | not null, indexed, foreign_key     |
| `sport`       | string    | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
* `home_team_id` references `teams`
* `away_team_id` references `teams`
* `venue_id` references `venues`
* index on `date`
* index on `home_team_id`
* index on `away_team_id`
* index on `venue_id`

## `venues`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              | 
| `name`        | string    | not null                           |
| `city`        | string    | not null                           |
| `state`       | integer   | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |

## `teams`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              |
| `name`        | string    | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |


## `tickets`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary_key              |
| `owner_id`    | integer   | not null, indexed, foreign_key     |
| `venue_id`    | integer   | not null, indexed, foreign_key     |
| `event_id`    | integer   | not null, indexed, foreign_key     |
| `price`       | float     | not null                           |
| `row`         | integer   | not null                           |
| `section`     | integer   | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |
* `owner_id` references `users`
* `venue_id` references `venues`
* `event_id` references `events`
* index on `owner_id`
* index on `venue_id`
* index on `event_id`