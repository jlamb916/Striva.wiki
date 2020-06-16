# **Striva Database Schema**
## **`users`**
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`Activities`**
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    | not null                       |
| `sport`       | string    | not null                       |
| `distance`    | float     | not null                       |
| `time`        | time      | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`

## **`Followings`**
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, indexed, primary key |
| `user_id`      | integer   | not null, indexed, foreign key |
| `following_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `user_id` references `users`
* `following_id` references `users`
* index on `[:user_id, :following_id], unique: true`

## **`Followers`**
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign key |
| `follower_id`  | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `user_id` references `users`
* `following_id` references `users`
* index on `[:user_id, :follower_id], unique: true`

## **`Comments`**
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `comment`      | string    | not null                       |
| `user_id`      | integer   | not null, indexed, foreign key |
| `activities_id`| integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `user_id` references `users`
* `activities_id` references `activities`
* index on `[:user_id, :activities_id]`

## **`Kudos`**
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign key |
| `activities_id`| integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* `user_id` references `users`
* `activities_id` references `activities`
* index on `[:user_id, :activities_id], unique: true`


