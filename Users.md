[Go to Home](./Home)

Users, as the name implies, are the ones who will use our API through a front-end, the endpoints will specify what can an user do.

# User Fields

|        field        | field type |            field options            |
| :-----------------: | :--------: | :---------------------------------: |
|        `id`         |  integer   | `!null`, `auto`, `f++`, `unq`, `pk` |
|       `name`        |   string   |               `!null`               |
|     `nickname`      |   string   |               `!null`               |
|       `email`       |   string   |           `!null`, `unq`            |
| `email_verified_at` |    date    |                                     |
|     `password`      |   string   |          `hashed`, `!null`          |
|    `created_at`     |    date    |           `!null`, `auto`           |
|    `updated_at`     |    date    |           `!null`, `auto`           |

### Unique fields
The `email` is unique so you can't have two users with the same email.

# Endpoints

The default endpoint is `<path>:<port>/users`.

Example: `http://localhost:8000/api/users`, `path` is `http://localhost`, `port` is `:8000/api`.

## Check the CRUD

<!-- To see the expected response click on the function, you'll be redirected to the page that specifies its behavior. -->

The path `/` is for the default endpoint, whatever after it will be after the default endpoint (`/email` => `<path>:<port>/users/email`)

| method |            function             | path            | check |
| :----- | :-----------------------------: | :-------------- | :---: |
| POST   |        `create new user`        | /               |       |
| POST   |        `login the user`         | /login          |       |
| POST   |        `logout the user`        | /logout         | auth  |
| GET    |       `return all users`        | /               | auth  |
| GET    | `return user with specified pk` | /:pk\<integer\> | auth  |
| PUT    | `change user with specified pk` | /:pk\<integer\> | auth  |
| DELETE | `delete user with specified pk` | /:pk\<integer\> | auth  |

<!--

| method |                                 function                                  | path            | check |
| :----- | :-----------------------------------------------------------------------: | :-------------- | :---: |
| POST   |              [create new user](./Users_post#create-new-user)              | /               |       |
| POST   |                [login the user](Users_post#login-an-user)                 | /login          |       |
| POST   |               [logout the user](Users_post#logout-an-user)                | /logout         | auth  |
| GET    |                [return all users](Users_get#get-all-users)                | /               | auth  |
| GET    |    [return user with specified pk](./Users_get#get-user-with-given-pk)    | /:pk\<integer\> | auth  |
| PUT    |  [change user with specified pk](./Users_put#update-user-with-given-pk)   | /:pk\<integer\> | auth  |
| DELETE | [delete user with specified pk](./Users_delete#delete-user-with-given-pk) | /:pk\<integer\> | auth  |

-->