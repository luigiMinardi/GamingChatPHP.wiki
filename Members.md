[Go to Home](./Home)

Members, are the users from a party in the platform, that means that the users that are in a party X is a member of this party.

# Member Fields

|    field     | field type |            field options            |
| :----------: | :--------: | :---------------------------------: |
|     `id`     |  integer   | `!null`, `auto`, `f++`, `unq`, `pk` |
|  `user_id`   |  integer   |            `!null`, `fk`            |
|  `party_id`  |  integer   |            `!null`, `fk`            |
| `created_at` |    date    |           `!null`, `auto`           |
| `updated_at` |    date    |           `!null`, `auto`           |

### Foreign key fields
The `user_id` are the users that are in the party and the `party_id` are the parties that has the users.

# Endpoints

The default endpoint is `<path>:<port>/members`.

Example: `http://localhost:8000/api/members`, `path` is `http://localhost`, `port` is `:8000/api`.

## Check the CRUD

The path `/` is for the default endpoint, whatever after it will be after the default endpoint (`/:pk<integer>` => `<path>:<port>/members/:pk<integer>`)

| method |              function              | path            | check |
| :----- | :--------------------------------: | :-------------- | :---: |
| POST   |        `create new member`        | /               |       |
| GET    |       `return all members`        | /               |       |
| GET    | `return member with specified pk` | /:pk\<integer\> |       |
| DELETE | `delete member with specified pk` | /:pk\<integer\> |       |
