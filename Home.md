# Welcome to the GamingChatPHP documentation!

To see the instalation of the api check the [README](https://github.com/luigiMinardi/GamingChatPHP#gaming-chat-with-php).

To use the deployed API, the base endpoint is `https://lug-php.herokuapp.com/api`. When you see `<path>:<port>` on the documentation just think of it at the base endpoint.

Here we will show how each endpoint works, its responses and behaviors and who can access each of them. 

I personally recommend you to take a look at this page and the installation (if willing to using locally) at README before start using the endpoints.

## Table of contents

🏁 **Gettin Started**

* [Home](./Home)
  * [Fields Dictionary](./Home#fields-acronyms-dictionary)
  * [Endpoints Dictionary](./Home#endpoints-acronyms-dictionary)
---
🚩 **Endpoints**
* [**Users**](./Users) 👥

* [**Games**](./Games) 🎮

* [**Parties**](./Parties) 🎉

* [**Messages**](./Messages) 💬

* [**Members**](./Members) 👥

<!--
  <details><summary><a href="./Users_post">POST</a></summary>

    * [Create New User](./Users_post#creating-one-normal-user)
    * [Create Admin User](./Users_post#creating-one-admin)
    * [Find user by Email](./Users_post#finding-user-by-email)
    * [Login user](./Users_post#login-a-user)
  </details>

  <details><summary><a href="./Users_get">GET</a></summary>

    * [Return all users](./Users_get#get-all-users)
    * [Return user by pk](./Users_get#get-user-with-given-pk)
  </details>

  <details><summary><a href="./Users_put">PUT</a></summary>
  
    * [Update user by pk](./Users_put#update-user-with-given-pk)
    * [Update user password by pk](./Users_put#update-password-of-user-with-given-pk)
  </details>

  <details><summary><a href="./Users_delete">DELETE</a></summary>

    * [Remove user by pk](./Users_delete#delete-user-with-given-pk)
  </details>

* [**Movies**](./Movies) 🎬️
  <details><summary><a href="./Movies_post">POST</a></summary>

    * [Create new movie](./Movies_post#create-new-movie)
  </details>

  <details><summary><a href="./Movies_get">GET</a></summary>

    * [Return all movies](./Movies_get#get-all-movies)
    * [Return all adult movies](./Movies_get#get-all-adult-movies)
    * [Return movie by pk](./Movies_get#get-one-movie)
    * [Return popular adult movies with given title](./Movies_get#get-all-adult-movies-with-title-and-popularity)
  </details>

  <details><summary><a href="./Movies_put">PUT</a></summary>

    * [Update movie by pk](./Movies_put#update-movie-with-given-pk)
  </details>

  <details><summary><a href="./Movies_delete">DELETE</a></summary>

    * [Remove movie by pk](./Movies_delete#delete-movie-with-given-pk)
  </details>

* [**Orders**](./Orders) 🧾
  <details><summary><a href="./Orders_post">POST</a></summary>

    * [Create new order](./Orders_post#create-new-order)
  </details>

  <details><summary><a href="./Orders_get">GET</a></summary>

    * [Return all orders](./Orders_get#get-all-orders)
    * [Return order by pk](./Orders_get#get-order-with-given-pk)
    * [Return popular orders](./Orders_get#get-orders-with-rating--6)
  </details>

  <details><summary><a href="./Orders_delete">DELETE</a></summary>

    * [Remove order by pk](./Orders_delete#delete-order-with-given-pk)
  </details>
-->
---


## Fields Acronyms dictionary
Those Acronyms are used on the `field options` column of the table (drawed in the documentation) that explain the fields of the tables (of the database).

| field options |      term      |                                                             mean                                                              |
| :-----------: | :------------: | :---------------------------------------------------------------------------------------------------------------------------: |
|      unq      |     unique     |                                           the value of the field can't be repeated                                            |
|     !null     |  not nullable  |                                              the vaue of the field is obligatory                                              |
|      f++      | auto increment |                                      the value of the field is incremented automatically                                      |
|  dft\<val\>   | default value  |                       the value said in \<val\> is setted by default in the field if no value is passed                       |
|     auto      |   automatic    | the ORM manage this field and you don't need to pass a value to it. (if you pass some value you may cause a bug so take care) |
|      pk       |  primary key   |                                            is a unique key that identifies a table                                            |
|      fk       |  foreign key   |                      is a unique key from other table that identifies a relationship between two tables                       |
|    hashed     |   encrypted    |                                        the value of the field is encrypted by the api                                         |

## Endpoints Acronyms dictionary
Those Acronyms are used on the `path` and `check` columns of the tables that explain the endpoints.

|      option      |                                                           behavior                                                           |
| :--------------: | :--------------------------------------------------------------------------------------------------------------------------: |
|       auth       |                           check if the user token is valid, if so, allows user to access endpoint                            |
| :\<val\>\<type\> | endpoint with `param`, the param name and type may vary, **the type isn't passed when using**, it's just for explain the bahaviour |

<!--
### Endpoints
The default endpoint is `<path>:<port>/movie-db`.
| method |                           function                           | path                       |  query param  |
| :----- | :----------------------------------------------------------: | :------------------------- | :-----------: |
| GET    |                 search movie in the movie-db                 | /search                    | ?q=\<search\> |
| GET    |          return upcomming movies from the movie-db           | /new                       |               |
| GET    |           return last movie added in the movie-db            | /latest                    |               |
| GET    |        return movies with best rating of the movie-db        | /top-rated                 |               |
| GET    | get movies that are similar to movie with pk in the movie-db | /similar-to/:pk\<integer\> |               |
| GET    |            return movie from the movie-db with pk            | /:pk\<integer\>            |               |
| GET    |       return reviews from the movie with specified pk        | /:pk\<integer\>/reviews    |               |
-->