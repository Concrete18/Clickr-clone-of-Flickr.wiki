# **Database Schema**

## `users`

| column name    | data type   | details               |
|----------------|-------------|-----------------------|
| id             | integer     | not null, primary key |
| userName       | string(25)  | not null, unique      |
| email          | string(80)  | not null, unique      |
| hashedPassword | string(80)  | not null              |
| avatar         | string(300) | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |

## `photos `

| column name    | data type   | details               |
|----------------|-------------|-----------------------|
| id             | integer     | not null, primary key |
| albumId        | integer     | not null              |
| title          | string(50) | not null               |
| description    | string(500) | not null              |
| imgUrl         | string(100) | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |

## `comments `

| column name    | data type   | details               |
|----------------|-------------|-----------------------|
| id             | integer     | not null, primary key |
| userId         | integer     | not null              |
| photoId        | integer     | not null              |
| commentBody    | string(500) | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |

## `albums `

| column name    | data type   | details               |
|----------------|-------------|-----------------------|
| id             | integer     | not null, primary key |
| userId         | integer     | not null              |
| title          | integer     | not null              |
| description    | string(500) | not null              |
| createdAt      | datetime    | not null              |
| updatedAt      | datetime    | not null              |