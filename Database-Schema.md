# Paymo Schema

## `Users`
| **column name** | **data type** | **details** | 
|---|---|---|
| `id` | bigint | not null, primary key |
| `first name` | string | not null, index [first name, last name] |
| `last name` | string | not null |
| `amount` | float | not null |
| `username` | string | not null, unique, indexed |
| `email` | string | not null, unique | 
| `phone` | string | not null, unique |
| `address` | string | not null |
| `picture` | string | optional |

## `Payments`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
| payer_id | bigint | not null, indexed |
| payee_id | bigint | not null, indexed |
| amount | integer | not null |
| body | string | not null |
| sticker | string | optional |

## `Requests`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
| requester_id | bigint | not null, indexed |
| requestee_id | bigint | not null, indexed |
| amount | integer | not null |
| body | string | not null |
| sticker | string | optional |

## `Mentions`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
| payment_id | bigint | not null |
| user_id | bigint | not null, indexed |
| username | string | not null |

## `Card`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
| user_id | bigint | not null, indexed |
| number | integer | not null |
| expiration | date | not null |
| zip code | integer | not null |

## `Bank Account`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
| user_id | bigint | not null, indexed |
| account | integer | not null |
| routing | integer | not null |

## `Friends`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
|  |||
||||
|||| 

## `Likes`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
||||
||||
||||

## `Comments`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
||||
||||
||||

## `Notifications`
| **column name** | **data type** | **details** | 
|---|---|---|
| id | bigint | not null, primary key |
||||
||||
|||| 