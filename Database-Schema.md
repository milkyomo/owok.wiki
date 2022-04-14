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
| sprite_url     | varchar   | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |

# Game
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| player_one_id  | integer   | not null, references User (users.id)|
| player_two_id  | integer   | not null, references User (users.id)|
| winner_id      | integer   | not null              |
| moves          | varchar   | not null              |
| is_private_one | boolean   | not null              |
| is_private_two | boolean   | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |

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
![image](https://user-images.githubusercontent.com/89059894/163325582-e90face3-8c00-4b96-80f3-c4ce00766b4b.png)