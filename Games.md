[Go to Home](./Home)

Games, are the groups of the platform, in these groups a user can create and join in parties to talk with other users trought messages.

# Game Fields

|      field      | field type |            field options            |
| :-------------: | :--------: | :---------------------------------: |
|      `id`       |  integer   | `!null`, `auto`, `f++`, `unq`, `pk` |
|     `title`     |   string   |           `!null`, `unq`            |
| `thumbnail_url` |   string   |               `!null`               |
|  `description`  |   string   |               `!null`               |
|      `url`      |    date    |               `!null`               |
|  `created_at`   |    date    |           `!null`, `auto`           |
|  `updated_at`   |    date    |           `!null`, `auto`           |

### Unique fields
The `title` is unique so you can't have two games with the same title.

# Endpoints

The default endpoint is `<path>:<port>/games`.

Example: `http://localhost:8000/api/games`, `path` is `http://localhost`, `port` is `:8000/api`.

## Check the CRUD

The path `/` is for the default endpoint, whatever after it will be after the default endpoint (`/:pk<integer>/parties` => `<path>:<port>/games/:pk<integer>/parties`)

| method |                   function                   | path                    | check |
| :----- | :------------------------------------------: | :---------------------- | :---: |
| POST   |              `create new game`               | /                       |       |
| GET    |              `return all games`              | /                       |       |
| GET    |       `return game with specified pk`        | /:pk\<integer\>         |       |
| GET    | `return parties from game with specified pk` | /:pk\<integer\>/parties | auth  |
| PUT    |       `change game with specified pk`        | /:pk\<integer\>         |       |
| DELETE |       `delete game with specified pk`        | /:pk\<integer\>         |       |
