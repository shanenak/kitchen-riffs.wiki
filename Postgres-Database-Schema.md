# Postgres Database Schema
## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `icon`            | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :recipes`
* `has_many :ratings`
* `has_many :notes`

## `recipes`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | bigint    | not null, primary key          |
| `name`           | string    | not null, indexed, unique      |
| `cuisine_id`     | bigint    | not null, indexed, foreign key |
| `author_id`      | bigint    | not null, indexed, foreign key |
| `ingredient_list`| array     | not null                       |
| `time_required`  | bigint    | not null                       |
| `servings`       | bigint    | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
* `author_id` references `users`
* `has_many :ingredients`
* `has_many :ratings`
* `belongs_to :cuisine` 
* `belongs_to :user`

## `ingredients`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | bigint    | not null, primary key          |
| `name`          | string    | not null, indexed, unique      |
| `recipe_id`     | bigint    | not null, indexed, foreign key |
| `serving`       | bigint    | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* `belongs_to :recipe`

## `ratings`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | string    | not null, indexed, foreign_key |
| `recipe_id`   | bigint    | not null, indexed, foreign key |
| `rating`      | int       | not null                       |
| `comment`     | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `belongs_to :user` 
* `belongs_to :recipe`

## `saved_recipes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | string    | not null, indexed, foreign_key |
| `recipe_id`   | bigint    | not null, indexed, foreign key |
| `notes`       | text      |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `belongs_to :user` 
* `belongs_to :recipe`