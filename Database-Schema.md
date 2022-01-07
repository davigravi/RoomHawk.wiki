# Database Schema

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashedPassword | string    | not null              |
| firstName      | string    | not null              |
| lastName       | string    | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

## Room

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| userId         | integer   | foreign key, not null |
| name           | string    | not null              |
| cityId         |integer    | foreign key, not null |
| description    | string    | not null              |
| number_rooms   | integer   | not null              |
| max_guest      | integer   | not null              |
| has_wifi       | boolean   | not null              |
| has_ac         | boolean   | not null              |
| has_free_parking | boolean  | not null              |
| price_per_night  | integer  | not null              |

* `userId` references `Users` table
* `cityId` references `City` table

## Reservations

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | primary key, not null |
| userId          | integer   | foreign key, not null |
| roomId          | integer   | foreign key, not null |
| start_date      |datetime   |  not null             |
| end_date        | datetime  | not null              |
| total_price     | integer   | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `userId` references `User` table
* `roomId` references `Room` table

## City

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | primary key, not null |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
| name            | string    |  not null             |
| stateId         | integer   | foreign key, not null | 

* `stateId` references `State` table



## State

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | primary key, not null |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |
| name            | string    |  not null             |
