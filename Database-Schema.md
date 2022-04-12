## Users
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

## Game
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| player_one     | integer   | not null, references User (user.id)|
| player_two     | integer   | not null, references User (user.id)|
| winner_id      | integer   | references User (user.id)|
| moves          | varchar   | not null              |
| is_private_one | boolean   | not null              |
| is_private_two | boolean   | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |

## Comments
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| owner_id       | integer   | not null, references User (user.id)|
| game_id        | integer   | not null, references Game (game.id)|
| username       | varchar   | not null              |
| content        | text      | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |


# Database Diagram
![image](https://user-images.githubusercontent.com/89059894/162881879-25ecb474-b670-4086-bbf0-0e108a721117.png)