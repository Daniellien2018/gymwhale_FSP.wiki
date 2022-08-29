# Postgres Database Schema
## Users
| Column Name | Data Type | Details|
|---|---|---|
|id|integer|not null, primary key   |
|  username|  string | not null, indexed, unique   |
|  email |  string | not null, indexed, unique   |
|  password_digest| string   |not null   |
| session_token | string    |not null, indexed, unique   |
|  created_at | datetime  | not null  |
|  updated_at | datetime  | not null  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many products
* has_many reviews


## Products
|Column| Data type | details|
|---|---|---|
|id| bigint  | not null, primary, key  |
|  name |  string  |  not null  |
| desc  |  text  |   |
| price  | decimal  | not null   |
|   created_at| timestamp  |  not null  |
|  modified_at | timestamp  | not null  |
* has_many reviews
* has_many shopping_sessions

## Reviews
| Column | data type | details   |
|---|---|---|
|  id | bigint   | not null, primary key   |
|  review | text  |  not nulll,  |
| user_id  | bigint  | not null, foreign key, indexed  |
|  product_id | bigint   |not null, foreign key, indexed   |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
* user_id references user
* product_id references product
* belongs_to user
* belongs_to product

## Shopping Session
|  Column | Datatype  | details |
|---|---|---|
|  id | bigint  | not null, primary key  |
|  user_id | bigint  | not null, foreign key, indexed  |
|  total | decimal  | not null, default '0.00'  |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
* unique_key session_index (id, user_id)
* user_id references user
* belongs_to users
* has_many cart_items

## cart_items







## 