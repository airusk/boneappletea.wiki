# Database Schema
## `users`

| column name       | data type |                        details |
|-------------------|:---------:|-------------------------------:|
| `id`              |  integer  |          not null, primary key |
| `name`            |   string  |                       not null |
| `email`           |   string  |      not null, indexed, unique |
| `password_digest` |   string  |                       not null |
| `session_token`   |   string  |      not null, indexed, unique |
| `created_at`      |  datetime |                       not null |
| `updated_at`      |  datetime |                       not null |

* index on `email, unique: true`
* index on `session_token, unique: true`


## `recipes`

| column name    | data type |                        details |
|----------------|:---------:|-------------------------------:|
| `id`           |  integer  |          not null, primary key |
| `title`        |   string  |                       not null |
| `body`         |   string  |                       not null |
| `user_id`      |  integer  |          not null, foreign key |
| `taggings_id`  |  integer  | not null, indexed, foreign key |
| `created_at`   |  datetime |                       not null |
| `updated_at`   |  datetime |                       not null |

* `taggings_id` references `taggings`


## `ingredients`

| column name  | data type |                        details |
|--------------|:---------:|-------------------------------:|
| `id`         |  integer  |          not null, primary key |
| `text`       |   string  |                       not null |
| `recipe_id`  |  integer  | not null, indexed, foreign key |
| `ord`        |  integer  |                       not null |
| `created_at` |  datetime |                       not null |
| `updated_at` |  datetime |                       not null |

* `recipe_id` references `recipe`


## `steps`

| column name  | data type |                        details |
|--------------|:---------:|-------------------------------:|
| `id`         |  integer  |          not null, primary key |
| `body`       |   string  |                       not null |
| `recipe_id`  |  integer  | not null, indexed, foreign key |
| `ord`        |  integer  |                       not null |
| `created_at` |  datetime |                       not null |
| `updated_at` |  datetime |                       not null |

* `recipe_id` references `recipe`


## `comments`

| column name    | data type |                        details |
|----------------|:---------:|-------------------------------:|
| `id`           |  integer  |          not null, primary key |
| `rating`       |  integer  |                       not null |
| `body`         |   string  |                       optional |
| `recipe_id`    |  integer  | not null, indexed, foreign key |
| `author_id`    |  integer  |          not null, foreign key |
| `created_at`   |  datetime |                       not null |
| `updated_at`   |  datetime |                       not null |

* `recipe_id` references `recipes`
* `author_id` references `users`
* index on `recipe_id`


## `tags`

| column name  | data type |                        details |
|--------------|:---------:|-------------------------------:|
| `id`         |  integer  |          not null, primary key |
| `category`   |  integer  |          not null, primary key |
| `recipe_id`  |  integer  |          not null, foreign key |
| `name`       |  string   |                       not null |
| `created_at` |  datetime |                       not null |
| `updated_at` |  datetime |                       not null |

* `recipe_id` references `recipes`


## `taggings`

| column name  | data type |                        details |
|--------------|:---------:|-------------------------------:|
| `id`         |  integer  |          not null, primary key |
| `recipe_id`  |  integer  | not null, indexed, foreign key |
| `tag_id`     |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime |                       not null |
| `updated_at` |  datetime |                       not null |

* `recipe_id` references `recipe`
* `tag_id` references `tags`