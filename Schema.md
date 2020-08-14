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
| author_id     | integer | not null, indexed, unique |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

* index on author_id, unique: true

## `Boards`

| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| author_id      | integer      | not null, indexed, unique |
| title      | string      | not null |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

* index on author_id, unique: true

## `Follows`

| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| user_id      | integer | not null, indexed, unique |
| follower_id      | integer      | not null, indexed, unique  |
| created_at | datetime      |    not null|
| updated_at | datetime      |    not null|

* index on user_id, unique: true
* index on follower_id, unique: true

## `board-pins`
| **column name**        | **data type**        | **details**  |
| ------------- |:-------------:| -----:|
| board_id      | integer | not null, indexed |
| pin_id      | integer | not null, indexed | 

* index on board_id, unique: true
* index on pin_id, unique: true