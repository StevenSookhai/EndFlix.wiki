## `users`
| column name  |  data type |  details |
|---|---|---|
|`id` | integer  | not null, primary key  |
| `email`  |  string | not null, indexed, unique  |
| `password_digest`  | string  |  not null |
|`session_token`|string| not null  |
|  `created_at` | datetime  |  not null |
| `updated_at`| datetime |not null|

- index on `email, unique: true`
- index on `session_token, unique: true`

## `profiles`
|column name|	data type|	details|
|---|---|---|
|`id`|	integer|	not null, primary key|
|`user_id`|	integer|	not null, indexed, foreign key|
|`name`	|string|	not null|
|`created_at`|	datetime|	not null|
|`updated_at`|	datetime|	not null|

- index on `name`
- index on `user_id`

## `lists`
|column name|	data type	|details|
|---|---|---|
|`id`	|integer	|not null, primary key|
|`profile_id`|	integer|	not null, indexed, foreign key|
|`video_id`|	integer	not null, indexed,| foreign key|
|`created_at`	|datetime	|not null|
|`updated_at`	|datetime	|not null|

index on `[:user_id, :video_id], unique: true`

## `movie`
|column name|	data type|	details|
|---|---|---|
|`id`|	integer|	not null, primary key|
|`name`	|string	|not null, indexed, unique|
|`type`|	string|	not null|
|`genre_id`|	string|	not null,foreign key, indexed|
|`description `| text	|not null|
|`created_at`|	datetime|	not null|
|`updated_at`|	datetime|	not null|

- index on `name, unique: true`
- `genre_id` references genres

## `genres`
|column name|	data type|	details|
|---|---|---|
|`id`|	integer	|not null, primary key|
|`name`|	string|	not null, indexed, unique|
|`created_at`	|datetime	|not null|
|`updated_at`|	datetime|	not null|

- index on `name, unique: true`