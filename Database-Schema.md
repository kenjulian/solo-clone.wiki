![DBSchema](https://github.com/kenjulian/solo-clone/blob/main/frontend/images/Screen%20Shot%202021-12-06%20at%203.40.31%20PM.png)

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
| picUrl        | varchar       | not null                  |
| songUrl.      | varchar       | not null                  |   
| title         | varchar       | not null                  |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |

* userId references users(id)
        -one user can have many songs
        -one song can only have one user

## Comments
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| userId        | integer       | not null, foreign-key     |
| songId        | integer       | not null, foreign-key     |
| content       | text          | not null                  | 
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |

* userId references users (id)
     -one user can have many comments
* songId references songs (id)
     -one comment can only have one song
