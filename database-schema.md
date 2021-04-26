
# **Database Schema**

## `users`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | Integer   | pk, not null |
| username | varchar | not null, unique |
| email | varchar | not null, unique |
| hashPW | varchar | not null |
| viewNSFW | bool | not null, default: false |
