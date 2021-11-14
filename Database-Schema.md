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
- index [first name, last name]

## `Payments`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `payer_id` | bigint | not null, indexed |
| `payee_id` | bigint | not null, indexed |
| `amount` | integer | not null |
| `body` | string | not null |
| `sticker` | string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `Requests`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `requester_id` | bigint | not null, indexed |
| `requestee_id` | bigint | not null, indexed |
| `amount` | integer | not null |
| `body` | string | not null |
| `sticker` | string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `Mentions`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `entity_id` | bigint | not null |
| `entity_type` | string | not null |
| `user_id` | bigint | not null, indexed |
| `username` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- entity: inclusion: { in: %w(payment comment) }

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
- type: inclusion: { in: %w(debit credit) }

## `Bank Account`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, indexed |
| `account` | integer | not null |
| `routing` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `Friends`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `user1_id` | bigint | not null |
| `user2_id` | bigint | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [user1_id, user2_id]

## `Likes`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `payment_id` | bigint | not null, index |
| `user_id` | bigint | not null, index |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [user_id, payment_id]

## `Comments`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `payment_id` | bigint | not null, index |
| `user_id` | bigint | not null, index |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index [user_id, payment_id]

## `Notifications`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `body` | string | not null |
| `user_id` | bigint | not null |
| `type` | string | not null |
| `data`| string | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- type will help determine the action buttons 
- data will be a json string
  - for friend request notifications, data will have the user id of the requester