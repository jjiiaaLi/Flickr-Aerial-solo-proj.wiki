# **Database Schema**

## `users`

| column name    | data type        | details                   |
|----------------|------------------|---------------------------|
| id             | integer          | not null, primary key     |
| username       | string           | not null, unique          |
| email          | string           | not null, indexed, unique |
| hashedPassword | binary string    | not null,                 |
| created_at     | datetime         | not null                  |
| updated_at     | datetime         | not null                  |


## `photos`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| source        | string    | not null              |
| userId        | integer   | not null, foreign key |
| tagId         | integer.  |foreign key            |
| caption       | string.   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |


* `userId` references `users` table
* `tagId` references `tags`

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| photoId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |


* `userId` references `user`
* `photoId` references `photo`


## `Album`

| column name    | data type | details.                |
|----------------|-----------|-------------------------|
|id              |integer.   |not null, primary key.   |
|name            |string.    |not null
|userId          |integer.   |not null, foreign key.   |
|photoId         |integer.   |not null, foreign key.   |

* `userId` references `user`
* `photoId` references `photo`

## `Tags`

| column name    | data type | details.                |
|----------------|-----------|-------------------------|
|id              |integer.   |not null, primary key    |
|name            |string     |not null


