[Database Schema](https://dbdiagram.io/d/6033c4e2fcdcb6230b20f28e)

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

## `Cards`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `question`        | string(255| not null, unique               |
| `answer`          | string255)| not null                       |
| `rating`          | integer   | not null                       |
| `category`        | string(50)| not null                       |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

## `Decks`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, foreign key          |
| `DeckName`        | string(50)| not null, unique               |
| `category`        | string(50)| not null                       |
| `cardNumbers`     | integer[] | not null                       |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

- Sequelize `belongsTo` `Users`
