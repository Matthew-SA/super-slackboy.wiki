# Schema

## Users
| Column          | Data Type     | Details                   |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
* Extras: user_status



## Channels
| Column          | Data Type     | Details                   |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| channel_name    | string        | not null, indexed, unique |
| creator_id      | integer       | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
* creator_id references users.

* Extras: Password protected channels.
* Extras: Hidden channels?
* Extras: Channel details / descriptions?



## Channel Memberships
| Column          | Data Type     | Details                   |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| user_id         | integer       | not null, foreign key     |
| channel_id      | integer       | not null, foreign key     |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
* user_id references users.
* channel_id references channels.


## Conversations (Direct Messages)
| Column          | Data Type     | Details                   |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| creator_id      | integer       | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
* creator_id references users.
* Note - direct message "room" very similar to standard chat room.  Does this need a unique table?


## Conversation Memberships
| Column          | Data Type     | Details                   |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| user_id         | integer       | not null, foreign key     |
| channel_id      | integer       | not null, foreign key     |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
* user_id references users.
* channel_id references channels.


## Messages
| Column          | Data Type     | Details                   |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| user_id         | integer       | not null, foreign key     |
| channel_id      | integer       | not null, foreign key     |
| body            | text          | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |
* user_id references users.
* channel_id references channels.

* Extras: user reactions?