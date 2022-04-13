# Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | varchar   | not null, unique      |
| email          | varchar   | not null, unique      |
| hashed_password| varchar   | not null              |
| wins           | integer   | not null              |
| losses         | integer   | not null              |
| draws          | integer   | not null              |
| sprite_id      | integer   | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |

# Game
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| moves          | varchar   | not null              |
| is_private_one | boolean   | not null              |
| is_private_two | boolean   | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |

# game_users (join)
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| game_id        | integer   | not null, references Game (games.id)|
| player_id      | integer   | not null, references User (users.id)|
| move_first     | boolean   | not null              |
| is_winner      | boolean   | not null              |

# Comments
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| game_id        | integer   | not null, references Game (games.id)|
| player_id      | integer   | not null, references User (users.id)|
| username       | varchar   | not null              |
| content        | text      | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |


# Database Diagram
![image](https://user-images.githubusercontent.com/89059894/163276312-40af7282-57d2-45a1-94eb-42166d6e51f8.png)