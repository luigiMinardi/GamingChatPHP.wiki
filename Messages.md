[Go to Home](./Home)

Messages, are the messages of the platform, that means that the text that a user send to other users to read in a party is a message.

# Message Fields

|    field     | field type |            field options            |
| :----------: | :--------: | :---------------------------------: |
|     `id`     |  integer   | `!null`, `auto`, `f++`, `unq`, `pk` |
|  `message`   |   string   |               `!null`               |
|  `user_id`   |  integer   |            `!null`, `fk`            |
|  `party_id`  |  integer   |            `!null`, `fk`            |
| `created_at` |    date    |           `!null`, `auto`           |
| `updated_at` |    date    |           `!null`, `auto`           |

### Foreign key fields
The `user_id` is the user that has sent the message (owner) and the `party_id` is the party that the message was sent.

# Endpoints

The default endpoint is `<path>:<port>/messages`.

Example: `http://localhost:8000/api/messages`, `path` is `http://localhost`, `port` is `:8000/api`.

## Check the CRUD

The path `/` is for the default endpoint, whatever after it will be after the default endpoint (`/:pk<integer>` => `<path>:<port>/messages/:pk<integer>`)

| method |              function              | path            | check |
| :----- | :--------------------------------: | :-------------- | :---: |
| POST   |        `create new message`        | /               |       |
| GET    |       `return all messages`        | /               |       |
| GET    | `return message with specified pk` | /:pk\<integer\> |       |
| PUT    | `change message with specified pk` | /:pk\<integer\> |       |
| DELETE | `delete message with specified pk` | /:pk\<integer\> |       |
