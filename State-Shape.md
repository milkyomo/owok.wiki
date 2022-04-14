```
state = {

    session: {
        user: {}
    },
    games: {
        id:  { ..., users: {}, comments: {}, all_comments: [] },
        id:  { ..., users: {}, comments: {}, all_comments: [] },
        ...,
        all_games: [ {}, {}, {}, ... ]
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
--> state.games
games: {
    id: {},
    id: {},
    ...,
    all_games: [ {}, {}, {}, ... ]
}

--> state.games[id]
games[id]: {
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

--> state.games[id].user_player_one (and user_player_two)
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

--> state.games[id].comments
comments: {
    id: Number,
    game_id: Number,
    player_id: Number,
    username: "",
    content: "",
    created_at: Date,
    updated_at: Date
}

--> state.games.all_games
all_games: [
    {
        ?
    }
]