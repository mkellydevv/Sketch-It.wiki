
# **Database Schema**

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | Primary Key, Not null |
| username | varchar | Unique, Not null |
| email | varchar | Unique, Not null |
| hashPW | varchar | Not null |
| viewNSFW | bool | Default: false, Not null |
| flagTolerance | smallint | Default: 1, Not null|
* `viewNSFW` will not be able to be true for this project. `flagTolerance` along with the `sketches` flagged column will allow me to quickly hide bad actors.

## `sketches`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | Primary Key, Not null |
| userId | integer | Foreign Key, Not null |
| sketchBookId | integer | Foreign Key, Not null |
| points | smallint[][][] | Not null |
| flagged | smallint | Default: 0, Not null |
| nsfw | bool | Default: false, Not null |
* `userId` references `users` table
* `sketchBookId` references `sketchBooks` table

## `sketchBooks`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | Primary Key, Not null |

## `tags`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | Primary Key, Not null |
| name | varchar | Not null |

## `joinSketchesTags`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | Primary Key, Not null |
| sketchId | integer | Foreign Key, Not null |
| tagId        | integer | Foreign Key, Not null |
* `sketchId` references `sketches` table
* `tagId` references `tagss` table

## `joinSketches`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | Primary Key, Not null |
| sourceId | integer | Foreign Key, Not null |
| responseId | integer | Foreign Key, Not null |
* `sourceId ` references `sketches` table
* `responseId ` references `sketches` table




