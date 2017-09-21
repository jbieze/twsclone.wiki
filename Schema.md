## `users`
| Column Name       | Data Type | DB-Level Constraints        |
|-------------------|-----------|-----------------------------|
| `id`              | integer   | not null, primary key       |
| `username`        | string    | not null, add_index         |
| `email`           | string    | not null, add_index         |
| `img_url`         | string    |                             |
| `password_digest` | string    | not null                    |
| `session_token`   | string    | not null, unique, add_index |
| `city_id`         | integer   |                             |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
* `city_id` references whichever `city` the `user` has selected as home
---
## `cities`
| Column Name       | Data Type | DB-Level Constraints        |
|-------------------|-----------|-----------------------------|
| `id`              | integer   | not null, primary key       |
| `name`            | string    | not null, add_index         |
| `user_id`         | integer   | not null, add_index         |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
* `user_id` references any `User`s who have set `city` as home city
---
## `events`
| Column Name       | Data Type | DB-Level Constraints        |
|-------------------|-----------|-----------------------------|
| `id`              | integer   | not null, primary key       |
| `city_id`         | integer   | not null, add_index         |
| `host_id`         | integer   | not null, add_index         |
| `attendee_id`     | integer   | not null, add_index         |
| `location`        | string    | not null                    |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
* `city_id` references the `city` in which an `event` is located
* `host_id` and `attendee_id` each refer to a `user` who is hosting or attending the `event`, respectively
---
## `join`
| Column Name       | Data Type | DB-Level Constraints        |
|-------------------|-----------|-----------------------------|
| `attendee_id`     | integer   | not null, add_index         |
| `event_id`        | integer   | not null, add_index         |
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |
* `attendee_id` references a `user` attending the `event`
* `event_id` references an `event`
* Allows a `user` to `has_many: events` and an `event` to `has_many: users`

  