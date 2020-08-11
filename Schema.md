## `Users`

| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| username      | string      |   not null, indexed, unique |
| email | string      |    not null, indexed, unique |
| password_digest      | string | not null |
| session_token      | string      |   not null, indexed, unique |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

* index on username, unique: true
* index on email, unique: true 
* index on session_token, unique: true 

## `Pins`

| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| author_id     | integer | not null, primary key |
| board_id      | string      |   |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

## `Boards`

| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| author_id      | string      | not null, primary key  |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

## `Follows`

| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| user_id      | integer | not null |
| follower_id      | integer      | not null  |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

## `Tags`
| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| tag_name      | string | not null |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

## `Tags-pins`
| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| tag_id      | integer | not null |
| pin_id      | integer | not null | 