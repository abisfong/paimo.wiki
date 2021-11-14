# Paymo Schema

## `Users`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `amount` | float | not null |
| `username` | string | not null, unique, indexed |
| `email` | string | not null, unique | 
| `phone` | string | not null, unique |
| `address` | string | not null |
| `picture` | string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [`first_name`, `last_name`]

## `Payments`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `payer_id` | bigint | not null, indexed |
| `payee_id` | bigint | not null, indexed |
| `amount` | float | not null |
| `body` | string | not null |
| `sticker` | string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index `payer_id`
- index `payee_id`
- `payer_id` references the `Users` table
- `payee_id` references the `Users` table

## `Requests`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `requester_id` | bigint | not null, indexed |
| `requestee_id` | bigint | not null, indexed |
| `amount` | float | not null |
| `body` | string | not null |
| `sticker` | string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index `requester_id`
- index `requestee_id`
- `requester_id` references the `Users` table
- `requestee_id` references the `Users` table

## `Mentions`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, indexed |
| `entity_id` | bigint | not null |
| `entity_type` | string | not null |
| `username` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `entity_type`: inclusion: { in: %w(payment request comment) }
- `user_id` references the `Users` table

## `Card`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, indexed |
| `number` | integer | not null |
| `expiration` | datetime | not null |
| `zipcode` | integer | not null |
| `type` | string | not null, |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `type`: inclusion: { in: %w(debit credit) }
- `user_id` references the `Users` table

## `Bank Account`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, indexed |
| `account` | integer | not null |
| `routing` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references the `Users` table

## `Friends`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user1_id` | bigint | not null |
| `user2_id` | bigint | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [`user1_id`, `user2_id`]
- `user1_id` references the `Users` table
- `user2_id` references the `Users` table

## `Likes`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, index |
| `payment_id` | bigint | not null, index |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [`user_id`, `payment_id`]
- `user_id` references the `Users` table
- `payment_id` references the `Payments` table

## `Comments`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, index |
| `payment_id` | bigint | not null, index |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [`user_id`, `payment_id`]
- `user_id` references the `Users` table
- `payment_id` references the `Payments` table

## `Notifications`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null |
| `body` | string | not null |
| `type` | string | not null |
| `data`| string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references the `Users` table
- `type` will help determine the action buttons 
- `data` will be a json string
  - for friend request notifications, `data` will have the `user_id` of the requester