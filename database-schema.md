
# **Database Schema**

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | pk, not null |
| username | varchar | not null, unique |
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

## `sketchBooks`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | pk, not null |

## `joinSketchBooksTags`

## `sketches`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer | pk, not null |
| sketchBookId | integer | fk, not null |
| tagId        | integer | fk, not null |




