# Goblinhood Schema

## `User`
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `first_name` | `string` | `not null` |
| `last_name` | `string` | `not null` |
| `email` | `string` | `not null`, `unique: true` |
| `session_token` | `string` | `not null` |
| `password_digest` | `string` | `not null` |
| `buying_power` | `integer` | `not null` |

add_index :user, :email, unique: true <br/>
has_many stocks through portfolio <br/>
has_many watched_stocks through watchlist <br/>
Buying Power is in cents. 
<br/>

## `Stock`
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `ticker` | `string` | `not null` | 

<br/>

## `Portfolio`
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `user_id` | `integer` | `not null: foreign key` |
| `stock_id` | `integer` | `not null: foreign key`|
| `num_shares` | `integer` | `not null` |

Joins :stock and :user tables
<br/>

## `Watchlist`
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `stock_id` | `integer` | `not null: foreign key`|
| `user_id` | `integer` | `not null: foreign key` |

add_index :watchlist, [:user_id, :stock_id], unique: true <br/>
Joins :stock and :user tables

<br/>

## `Transactions`
| column_name | data_type | details |
|-------------|-----------|-------------------------|
| `id` | `integer` | `not null: primary key`|
| `user_id` | `integer` | `not null: foreign key` |
| `stock_id` | `integer` | `not null: foreign key` |
| `stock_difference` | `integer` | `not null`|
| `transaction_date` | `date` | `not null` |

Joins :user and :stock tables <br/>
Stock Difference is number of shares bought or sold