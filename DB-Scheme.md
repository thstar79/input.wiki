![schema](https://user-images.githubusercontent.com/89172742/158239310-f153f0f9-6fe3-4f2c-b824-09a3f59d544c.png)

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
| userId     | integer   | not null, foreign key |
| gameId     | integer   | not null, foreign key |


* `userId` references `users` table
* `gameId` references `games` table

## `Comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| comment       | text      | not null              |
| storyId      | integer   | not null, foreign key |

* `storyId` references `stories` table

## `Games`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null                       |
| description   | text      | not null                       |
| genre         | string    | not null                       |
| releaseDate   | date only | not null                       |

## `StoryCoins`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| count         | integer   | not null                       |
| storyId      | integer   | not null, foreign key          |
| userId       | integer   | not null, foreign key          |

* `storyId` references `stories` table
* `userId` references `users` table

## `CommentCoins`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| count         | integer   | not null                       |
| userId        | integer   | not null, foreign key          |
| comment_id    | integer   | not null, foreign key          |

* `userId` references `users` table
* `commentId` references `comments` table

## `Follows`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| followee      | integer   | not null, foreign key          |
| follower      | integer   | not null, foreign key          |

* `followee` references `users` table
* `follower` references `users` table

