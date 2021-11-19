# Paymo Schema

## `users`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `amount` | integer | not null |
| `username` | string | not null, unique |
| `email` | string | not null, unique | 
| `password_digest` | string | not null |
| `session_token` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [`first_name`, `last_name`]
- index `username`
- index `email`
- `has-many liked-transactions`
- `has-many transactions`
- `has-many notifications`

## `transactions`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `payer_id` | bigint | not null, indexed |
| `payee_id` | bigint | not null, indexed |
| `type` | boolean | not null |
| `amount` | float | not null |
| `body` | string | not null |
| `sticker` | string | optional |
| `privacy` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index `payer_id`
- index `payee_id`
- `payer_id` references the `users` table
- `payee_id` references the `users` table
- `type`: true is payment, false is request
- `privacy` inclusion: { in: %w(public private friends) }
- `has-many likes`
- `has-many comments`

## `friends`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user1_id` | bigint | not null |
| `user2_id` | bigint | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [`user1_id`, `user2_id`], unique: true
- `user1_id` references the `users` table
- `user2_id` references the `users` table

## `likes`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, index |
| `payment_id` | bigint | not null, index |
| `pending` | boolean | not null, default: true |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [`user_id`, `payment_id`], unique: true
- `user_id` references the `users` table
- `payment_id` references the `payments` table
- `belongs-to transaction`
- `belongs-to user`

## `comments`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, index |
| `payment_id` | bigint | not null, index |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index `user_id` 
- index `payment_id`
- `user_id` references the `users` table
- `payment_id` references the `payments` table
- `belongs-to transaction`
- `belongs-to user`

# BONUS

## `notifications`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null |
| `body` | string | not null |
| `type` | string | not null |
| `data`| string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references the `users` table
- `type` will help determine the action buttons 
- `data` will be a json string
  - for friend request notifications, `data` will have the `user_id` of the requester
- `belongs-to user`