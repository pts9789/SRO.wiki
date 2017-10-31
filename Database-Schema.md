# **Schema**

## Users

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null                  |
| `username`        | string    | not null, unique          |
| `email`           | string    | not null                  |           
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null                  |

## Show

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null                  |
| `title`           | string    | not null                  |
| `type`            | string    | not null                  |
| `year `           | integer   | not null                  |           
| `status`          | string    | not null                  |
| `theater info`    | string    | not null                  |
| `critic_consensus`| text      |                           |
| `img_url`         | string    | not null                  | 

## Review

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null                  |
| `type `           | string    | not null                  |   
| `author_name`     | string    | not null                  |
| `body`            | text      | not null                  |
| `score`           | integer   | not null                  |
| `show_id `        | integer   | not null, foreign key     |
| `author_id `      | integer   |                           |   
| `publication`     | string    |                           |
| `link_to_review`  | string    |                           |          

## User Shows To See 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null                  |
| `user_id`         | integer   | not null, foreign key     |     
| `show_id`         | integer   | not null, foreign key     |

  