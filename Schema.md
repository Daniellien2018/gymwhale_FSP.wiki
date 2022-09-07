# Postgres Database Schema
## Users
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  username|  string | not null, indexed, unique   |
|  email |  string | not null, indexed, unique   |
|  password_digest| string   |not null   |
| session_token | string    |not null, indexed, unique   |
|  created_at | datetime  | not null  |
|  updated_at | datetime  | not null  |
```
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many products
* has_many reviews
```

## Products
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  name |  string  |  not null  |
|  category_id|  bigint  |  not null  |
| desc  |  text  |   |
| price  | decimal  | not null   |
|   created_at| timestamp  |  not null  |
|  modified_at | timestamp  | not null  |
```
* has_many reviews
* has_many cartItems
* belongs_to category
```

## Categories
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  name |  string  |  not null  |
|   created_at| timestamp  |  not null  |
|  modified_at | timestamp  | not null  |
* has_many products


## Cart Items
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
| user_id| bigint  | not null,foreign key, indexed  |
|  product_id | bigint  | not null, foreign key, indexed  |
| quantity  | integer  | not null  |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
```
* user_id references user
* product_id references product
* belongs_to user
* belongs_to product
```

## Reviews
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  review | text  |  not nulll,  |
| user_id  | bigint  | not null, foreign key, indexed  |
|  product_id | bigint   |not null, foreign key, indexed   |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
```
* user_id references user
* product_id references product
* belongs_to user
* belongs_to product
```


***

## Shopping Session
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  user_id | bigint  | not null, foreign key, indexed  |
|  total | decimal  | not null, default '0.00'  |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
* unique_key session_index (id, user_id)
* user_id references user
* belongs_to users
* has_many cart_items

## Order Items
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  order_id |bigint   | not null, foreign key, indexed  |
|  product_id | bigint  | not null, foreign key, indexed   |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
* order_id references order details
* product_id references product


## Order Details
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  user_id |bigint   | not null, foreign key, indexed  |
|  payment_id | bigint   | not null, foreign key, indexed   |
|   total| decimal  |not null, default '0.00'   |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
* user_id references user
* payment_id references payment_details
* belongs_to user
* belons_to payment_details



## Payment Details 
| Column Name | Data Type | Details|
|---|---|---|
|id|bigint|not null, primary key   |
|  order_id | bigint  |not null, foreign key, indexed   |
|  amount | decimal   | not null, default '0.00'  |
| status | varchar  |not null, default 'unpaid'   |
|  payment_type | varchar  |not null, default 'unpaid'   |
|  created_at | timestamp   | not null  |
|  modified_at  | timestamp  | not null   |
* order_id references order details
* belongs_to order_details