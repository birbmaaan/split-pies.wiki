# Postgres Database Schema

## `users`

| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest`| string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `bills`

| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `description` | string | not null |
| `category` | string | not null |
| `amount` | float | not null |
| `author_id`| integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `author_id`

## `comments`

| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `author_id` | string | not null, indexed, foreign key |
| `bill_id`| string | not null, indexed, foreign key |
| `parent_comment_id` | integer | not null, indexed, unique, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `author_id`
* index on `bill_id`
* index on `parent_comment_id`

## `groups`

| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `creator_id` | string | not null, indexed, foreign key |
| `_id`| string | not null, indexed, foreign key |
| `parent_comment_id` | integer | not null, indexed, unique, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |