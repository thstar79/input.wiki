![image](https://user-images.githubusercontent.com/50850699/157925614-5e9238bb-e4de-4659-9e87-12f776f09123.png)

# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName   | string    | not null,                 |
| lastName    | string    | not null,                 |
| userName    | string    | not null, unique          |
| email       | string    | not null, unique          |

## `stories`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| content     | text      | not null              |
| topicType   | string    | not null              |
| user_id     | integer   | not null, foreign key |
| game_id     | integer   | not null, foreign key |


* `user_id` references `users` table
* `game_id` references `games` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| comment       | string    | not null              |
| story_id      | integer   | not null, foreign key |

* `story_id` references `stories` table

## `games`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | integer   | not null                       |
| description   | integer   | not null                       |
| genre         | integer   | not null                       |
| releaseDate   | date      | not null                       |
