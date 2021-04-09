# **Database Schema**

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | Integer   | Not Null, Primary Key |
| firstName   | String    | Not Null              |
| lastName    | String    | Not Null              |
| email       | String    | Not Null, Unique      |
| hashPW      | String    | Not Null              |
| created_at  | dateTime  | Not Null              |
| updated_at  | dateTime  | Not Null              |

* unique: true`

## `lists`

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | Integer   | Not Null, Primary Key |
| userId       | Integer   | Not Null, Foreign Key |
| name         | String    | Not Null              |
| created_at   | dateTime  | Not Null              |
| updated_at   | dateTime  | Not Null              |


* `userId` references `users` table

## `tasks`

| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | Integer   | Not Null, Primary Key   |
| name        | String    | Not Null                |
| complete    | Boolean   | Not Null, Default False |
| date        | dateTime  |                         |
| notes       | Text      |                         |
| listsId     | Integer   | Not Null, Foreign Key   |
| sets        | Integer   | Not Null, Greater > 0   |
| reps        | Integer   | Greater > 0             |
| duration    | Integer   |                         |
| repeats     | Integer   | Not Null, Default False |
| created_at  | dateTime  | Not Null                |
| updated_at  | dateTime  | Not Null                |



* `listsId` references `lists` table
