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










![Database Schema](https://i.imgur.com/6aD9oew.png)