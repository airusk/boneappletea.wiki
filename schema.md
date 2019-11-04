# Database Schema
## `users`

| column name       | data type |                        details |
|-------------------|:---------:|-------------------------------:|
| `id`              |  integer  |          not null, primary key |
| `name`            |   string  |                       not null |
| `location`        |   string  |                       not null |
| `email`           |   string  |      not null, indexed, unique |
| `password_digest` |   string  |                       not null |
| `session_token`   |   string  |      not null, indexed, unique |
| `author_id`       |  integer  |      not null, indexed, unique |
| `created_at`      |  datetime |                       not null |
| `updated_at`      |  datetime |                       not null |

* index on `email, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `recipes`

| column name    | data type |                        details |
|----------------|:---------:|-------------------------------:|
| `id`           |  integer  |          not null, primary key |
| `title`        |   string  |                       not null |
| `rating`       |  integer  |              not null, indexed |
| `body`         |   string  |                       not null |
| `media_links`  |    blob   |                                |
| `author_name`  |   string  |                       not null |
| `issue_date`   |   string  |                       not null |
| `publish_date` |   string  |                       not null |
| `created_at`   |  datetime |                       not null |
| `updated_at`   |  datetime |                       not null |

* `tag_id` references `tags`
* index on `rating`


## `comments`

| column name    | data type |                        details |
|----------------|:---------:|-------------------------------:|
| `id`           |  integer  |          not null, primary key |
| `rating`       |   string  |                       not null |
| `body`         |   string  |                       not null |
| `recipe_id`    |  integer  | not null, indexed, foreign key |
| `author_id`    |  integer  |          not null, foreign key |
| `publish_date` |   string  |                       not null |
| `created_at`   |  datetime |                       not null |
| `updated_at`   |  datetime |                       not null |

* `recipe_id` references `recipes`
* `author_id` references `users`
* index on `recipe_id`


## `tags`

| column name  | data type |                        details |
|--------------|:---------:|-------------------------------:|
| `id`         |  integer  |          not null, primary key |
| `recipe_id`  |  integer  |          not null, foreign key |
| `name`       |  string   |                       not null |
| `created_at` |  datetime |                       not null |
| `updated_at` |  datetime |                       not null |

* `recipe_id` references `recipes`