# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `location`        | string    |                           |
| `biography`       | text      |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `projects`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `title`          | string    | not null              |
| `category_id`    | integer   | not null, indexed, foreign key |
| `author_id`      | integer   | not null, indexed, foreign key |
| `location`       | string    |                       |
| `description`    | text      | not null              |
| `end_date`       | date      | not null              |
| `campaign`       | text      | not null              |
| `funding_goal`   | integer   | not null              |
| `amount_pledged` | integer   | not null              |
| `risks`          | text      | not null              |
| `updates`        | text      |                       |
| `faq`            | text      |                       |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |

* index on `author_id`
* index on `category_id`
* `author_id` references `users`
* `category_id` references `categories`

## `categories`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `category_name` | string    | not null, indexed     |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

* index on `category_name`

## `rewards`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `project_id`    | integer   | not null, indexed, foreign key |
| `title`         | string    | not null                       |
| `description`   | text      | not null                       |
| `pledge_amount` | integer   | not null                       |
| `est_delivery`  | date      |                                |
| `ships_to`      | string    |                                |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `project_id, unique: true`
* `project_id` references `projects`

## `backings`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `backer_id`      | integer   | not null, indexed, foreign key |
| `backing_amount` | integer   | not null                       |
| `reward_id`      | integer   | not null, indexed, foreign key |
| `project_id`     | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `backer_id, unique: true`
* index on `project_id, unique: true`
* index on `reward_id, unique: true`
* `backer_id` references `users`
* `project_id` references `projects`
* `reward_id` references `rewards`