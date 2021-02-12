# **Database Schema**

## `gameCollection`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| name              | string    | not null                       |
| key               | string    | not null                       |


## `gameData`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| tournyRound       | integer   | not null                       |
| firstRoundOrder   | enum      | not null                       |
| secondRoundOrder  | enum      | not null                       |
| finalRoundOrder   | enum      | not null                       |
| finalRoundNum     | integer   | not null                       |
| collectionId      | integer   | not null, foreign key          |
| playerId          | integer   | not null, foreign key          |

* `collectionId` references `gameCollection` table
* `playerId` references `playerData` table

## `playerData`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| faction           | string    | not null                       |
| playerColor       | string    | not null                       |
| finalScore        | string    | not null                       |
| firstStrat        | string    | not null                       |
| secondStrat       | string    | not null                       |
| finalStrat        | string    | not null                       |
