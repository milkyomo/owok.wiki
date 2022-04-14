```
state = {

    session: {
        user: {}
    },
    current_game: {
        ...,
        users: {},
        comments: {}
    }

}
```

***

## State
```
state: {
    session: {},
    games: {}
}
```
## Session
```
user: {
    id: Number,
    username: ""
    email: "",
    wins: Number,
    losses: Number,
    draws: Number,
    sprite_url: "",
    created_at: Date,
    updated_at: Date
}
```
## Games
```
--> state.current_game
current_game: {
    id: Number,
    player_one_id: Number,
    player_two_id: Number,
    winner_id: Number,
    moves: ""
    is_private_one: Boolean,
    is_private_two: Boolean,
    created_at: Date,
    updated_at: Date
    user_player_one: {}
    user_player_two: {}
    comments: {}
}

--> state.current_game.user_player_one (and user_player_two)
user_player_one: {
    id: Number,
    username: ""
    email: "",
    wins: Number,
    losses: Number,
    draws: Number,
    sprite_url: "",
    created_at: Date,
    updated_at: Date
}

--> state.current_game.comments
comments: {
    id: Number,
    game_id: Number,
    player_id: Number,
    username: "",
    content: "",
    created_at: Date,
    updated_at: Date
}