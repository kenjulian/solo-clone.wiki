## Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | PK, not null              |
| username      | varchar(30)   | not null, unique          |
| email         | varchar(256)  | not null, unique          |
| hashedPassword| varchar       | not null                  |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |

## Songs
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| userId        | integer       | not null, foreign-key     |
| albumId       | integer       | not null, foreign key     |
| url           | varchar       | not null                  |
| title         | varchar       | not null
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |

* userId references users(id)
* albumId references albums(id)