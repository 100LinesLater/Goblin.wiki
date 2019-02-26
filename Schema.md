# Goblinhood Schema

## User
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `first_name` | `string` | `not null` |
| `last_name` | `string` | `not null` |
| `email` | `string` | `not null` |
| `session_token` | `string` | `not null` |
| `password_digest` | `string` | `not null` |
| `buying_power` | `integer` | `not null` |

<br/>

## Stock
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `ticker` | `string` | `not null` | 

<br/>

## Portfolio
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `user_id` | `integer` | `not null: foreign key` |
| `stock_id` | `integer` | `not null: foreign key`|
| `stock_amount` | `integer` | `not null` |

<br/>

## Watchlist
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `stock_id` | `integer` | `not null: foreign key`|
| `user_id` | `integer` | `not null: foreign key` |

<br/>

## Transactions
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `user_id` | `integer` | `not null: foreign key` |
| `stock_id` | `integer` | `not null: foreign key` |
| `stock_difference` | `integer` | `not null`|
| `transaction_date` | `date` | `not null` |