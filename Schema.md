## Users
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

## Events
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary_key |
| `date`        | date      | not null, indexed     |
| `team_id`     | integer   | not null, indexed     |
| `city_id`     | integer   | not null, indexed     |
| `state_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `date`
* index on `team_id`
* index on `city_id`
* index on `state_id`

## Venues
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary_key |
| `name`        | string    | not null              |
| `city_id`     | integer   | not null, indexed     |
| `state_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `city_id`
* index on `state_id`

## Cities
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary_key |
| `name`        | string    | not null              |
| `state_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `state_id`

## States
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary_key |
| `name`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## Teams
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary_key |
| `name`        | string    | not null              |
| `sport`       | string    | not null              |
| `city_id`     | integer   | not null, indexed     |
| `state_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `city_id`
* index on `state_id`

## Tickets
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary_key |
| `owner_id`    | integer   | not null, indexed     |
| `venue_id`    | integer   | not null, indexed     |
| `event_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `owner_id`
* index on `venue_id`
* index on `event_id`