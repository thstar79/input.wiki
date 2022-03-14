![image](https://user-images.githubusercontent.com/89172742/158004284-ae44ee17-2041-442e-ba2d-7763bba60964.png)

# **Database Schema**

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName   | string    | not null,                 |
| lastName    | string    | not null,                 |
| userName    | string    | not null, unique          |
| email       | string    | not null, unique          |
| password    | string    | not null                  |

## `Stories`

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

## `Comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| comment       | text      | not null              |
| story_id      | integer   | not null, foreign key |

* `story_id` references `stories` table

## `Games`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null                       |
| description   | text      | not null                       |
| genre         | string    | not null                       |
| releaseDate   | dateOnly  | not null                       |

## `StoryCoins`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| count         | integer   | not null                       |
| story_id      | integer   | not null, foreign key          |
| user_id       | integer   | not null, foreign key          |

* `story_id` references `stories` table
* `user_id` references `users` table

## `CommentCoins`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| count         | integer   | not null                       |
| userId        | integer   | not null, foreign key          |
| comment_id    | integer   | not null, foreign key          |

* `user_id` references `users` table
* `comment_id` references `comments` table

## `Follows`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| followee      | integer   | not null, foreign key          |
| follower      | integer   | not null, foreign key          |

* `followee` references `users` table
* `follower` references `users` table

