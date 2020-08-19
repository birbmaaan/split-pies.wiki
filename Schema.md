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
| `amount` | integer | not null |
| `split` | string | not null |
| `author_id`| integer | not null, indexed, foreign key |
| `pay_partner_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* `pay_partner_id` references `users`
* index on `author_id, unique: true`
* index on `pay_partner_id, unique: true`

## `comments`

| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `content` | string | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `bill_id`| integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* `bill_id` references `bills`
* index on `author_id, unique: true`
* index on `bill_id, unique: true`

## `friends`
| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer | not null, foreign key, indexed with friend_id, invited_friend_id |
| `friend_id` | integer | not null, foreign key, indexed with user_id |
| `invited_friend_id` | integer | not null, foreign key, indexed with user_id |
| `pending` | boolean | not null |

* `user_id` references `users`
* `friend_id` references `users`
* index on `[friend_id, user_id], unique: true`

## `invited_users`
| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `email` | string | not null, indexed, unique |

* index on `email, unique: true`