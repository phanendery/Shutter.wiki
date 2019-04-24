Welcome to the Full-Stack-Project wiki!

This is a website clone of 500px. The primary focus will be selling a platform for photographers around the world to share and sell their Art.

MVP CheckList

1.User Login - 1 Day
2.Posting picture - 1 Day
3.Users being able to follow other Users - 1 Day
4.Home Feed - 1 Day
5.Profile Page - 1 Day

Future Feature List: Tags, Discover, Notifications


# Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed         |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `session_token, unique: true`

## `pictures`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `body`       |  string   | not null                       | //How to add picture? |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- index on `user_id`

## `follows`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- index on `[:user_id], unique: true`
- index on `:user_id, unique: true`

