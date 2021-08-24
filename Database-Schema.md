

# Users
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| username | string(50) | not null, unique |
| email | string(255) | not null, unique |
| address |  string(255)  | not null |
| hashed_password |  string(255)  | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |


# images
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| user_id | int | not null |
| caption | string(50) | not null |
| image |  text  | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |


# comments
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| product_id | int | not null, unique |
| user_id | int | not null |
| description | string(100) | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |


# followers
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| user_id | int | not null |
| follower_id | int | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |


# likes
| column name | data type | details|
| ---- | ------ | ------------ |
| id | integer | not null, PK |
| image_id | int | not null |
| user_id | int | not null |
| created_at |  date  | not null |
| updated_at |  date  | not null |



![Database Schema](https://i.imgur.com/6aD9oew.png)