[Database Schema](https://dbdiagram.io/d/6033c4e2fcdcb6230b20f28e)

Still do not particularly understand I guess what I am wondering is if I am suppose to have
'Deck' table that I pull my cards into as well as tag id and then add that single deck to the 'Decks' table?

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
| `subject `        | string(50)| not null                       |
| `cards`.          | [].       | not null                       |
| `deckId`          | integer.  | not null                       |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

- Sequelize `belongsTo` `Users`

##Deck

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `deckName`        | string(50)| not null, unique
| `subject`         | string(50)| not null                       |
| `cardId`          | integer[] | not null, foreign key          |
| `tagId`           | integer   | not null, foreign key          |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |

##tags

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `tag`             | string(20)| not null                       |
| `createdAt`       | timestamp | not null                       |
| `updatedAt`       | timestamp | not null                       |
