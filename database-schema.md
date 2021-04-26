
# **Database Schema**

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | Primary Key, Not null |
| username | varchar | Unique, Not null |
| email | varchar | not null, unique |
| hashPW | varchar | not null |
| viewNSFW | bool | not null, default: false |

## `sketches`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | pk, not null |
| userId | integer | fk, not null |
| sketchBookId | integer | fk, not null |
| responseId | integer | fk |
| points | smallint[][][] | not null |
| flagged | smallint | not null, default: 0 |
| nsfw | bool | not null, default: false |
* `userId` references `users` table
* `sketchBookId` references `sketchBooks` table
* `responseId` references `sketches` table

## `sketchBooks`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | pk, not null |

## `tags`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | pk, not null |
| name | varchar | not null |

## `joinSketchBooksTags`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | pk, not null |
| sketchBookId | integer | fk, not null |
| tagId        | integer | fk, not null |
* `sketchBookId` references `sketchBooks` table
* `tagId` references `tagss` table




