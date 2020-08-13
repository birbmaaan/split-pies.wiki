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

## `friends`
| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `friend_id` | integer | not null, foreign key |

* `user_id` references `users'
* `friend_id` references `users`

## `pending_friends`
| **column name**  | **data type**  | **details** |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `pending_friend_id` | integer | not null, foreign key |

* `user_id` references `users`
* `pending_friend_id` references `users`

Schema: The only thing that you're missing is a way of keeping track of friends. It should be a joins table between users, but also think about how you would need to implement friend requests and how thats represented in your backend.