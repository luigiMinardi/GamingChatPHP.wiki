[Go to Home](./Home)

Parties, are the chats of the platform, in these parties a user can send messages and read messages from other users.

# Party Fields

|     field     | field type |            field options            |
| :-----------: | :--------: | :---------------------------------: |
|     `id`      |  integer   | `!null`, `auto`, `f++`, `unq`, `pk` |
|    `name`     |   string   |               `!null`               |
| `description` |   string   |               `!null`               |
|   `user_id`   |  integer   |            `!null`, `fk`            |
|   `game_id`   |  integer   |            `!null`, `fk`            |
| `created_at`  |    date    |           `!null`, `auto`           |
| `updated_at`  |    date    |           `!null`, `auto`           |

### Foreign key fields
The `user_id` is the user that has created the party (owner) and the `game_id` is the game that the party is from.

# Endpoints

The default endpoint is `<path>:<port>/parties`.

Example: `http://localhost:8000/api/parties`, `path` is `http://localhost`, `port` is `:8000/api`.

## Check the CRUD

The path `/` is for the default endpoint, whatever after it will be after the default endpoint (`/:pk<integer>/messages` => `<path>:<port>/parties/:pk<integer>/messages`)

| method |                   function                   | path                    | check |
| :----- | :------------------------------------------: | :---------------------- | :---: |
| POST   |              `create new party`               | /                       |       |
| GET    |              `return all parties`              | /                       |       |
| GET    |       `return party with specified pk`        | /:pk\<integer\>         |       |
| GET    | `return messages from party with specified pk` | /:pk\<integer\>/messages | auth  |
| PUT    |       `change party with specified pk`        | /:pk\<integer\>         |       |
| DELETE |       `delete party with specified pk`        | /:pk\<integer\>         |       |
