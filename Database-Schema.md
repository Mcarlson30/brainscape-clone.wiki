[Database Schema](https://dbdiagram.io/d/6033c4e2fcdcb6230b20f28e)

Still not particularly sure if this is correct or getting closer.

## `Users`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `firstName`       | string(50)| not null                       |
| `lastName`        | string(50)| not null                       |
| `email`           | string(50)| not null, unique               |
| `hashedPassword`  | string.binary| not null.                   |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

- `User` has many decks

## `Decks`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, foreign key          |
| `DeckName`        | string(50)| not null, unique               |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

- Sequelize `belongsTo` `Users`

## `Cards`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `deckId`.         | integer.  | not null                       |
| `question`        | string(255| not null, unique               |
| `answer`          | string255)| not null                       |
| `rating`          | integer   | not null                       |
| `categoryId`      | integer.  | not null, foreign key          |
| `tagId`.          | integer.  | not null, foreign key          |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

##tags

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string(20)| not null                       |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

##categories

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string(20)| not null                       |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |