## `Users`
| column name    | data type     | details                   |
| -------------  |:-------------:| -------------------------:|
| `id`             | integer       | not null, primary key     |
| `username`       | string        | not null, indexed         |
| `email`          | string        | not null, indexed, unique |
| `password_digest`| string        | not null                  |
| `session_token`  | string        | not null, indexed, unique |
| `title`          | string        |                           |
| `description`    | string        |                           |
| `created_at`	 | datetime	 | not null                  |
| `updated_at`	 | datetime	 | not null                  |
- index on `username`, unique: true
- index on `email`, unique: true
- index on `session_token`, unique: true

## `Posts`
| column name   | data type     | details                        |
| ------------- |:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `post_type`     | string        | not null                       |
| `title`         | string        |                                |
| `description`   | text          |                                |
| `created_at`	| datetime	| not null                       |
| `updated_at`	| datetime	| not null                       |
- index on `user_id`

## `PostMedia`
| column name | data type | details                        |
| ----------- |:---------:| ------------------------------:|
| `id`          | integer   | not null, primary key          |
| `post_id`     | integer   | not null, indexed, foreign key |
| `url`         | string    | not null                       |
| `type`        | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- index on `post_id`

## `Follows`
| column name | data type | details                        |
| ----------- |:---------:| ------------------------------:|
| `user_id`     | integer   | not null, indexed, foreign key |
| `follower_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- index on `user_id`
- index on `follower_id`
- index on [`user_id`, `follower_id`], unique

## Likes
| column name | data type | details                        |
| ----------- |:---------:| ------------------------------:|
| `user_id`     | integer   | not null, indexed, foreign key |
| `post_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- index on `user_id`
- index on `post_id`
- index on [`user_id`, `post_id`], unique

## Reblogs
| column name | data type | details                        |
| ----------- |:---------:| ------------------------------:|
| `user_id`     | integer   | not null, indexed, foreign key |
| `post_id`     | integer   | not null, indexed, foreign key |
| `description` | text      |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- index on `user_id`
- index on `post_id`
- index on [`user_id`, `post_id`], unique

## Tags
| column name | data type | details               |
| -----------:| ---------:| ---------------------:|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
- index on `name`

## Taggings
| column name | data type | details                        |
| ----------- |:---------:| ------------------------------:|
| `tag_id`      | integer   | not null, indexed, foreign key |
| `post_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- index on `tag_id`
- index on `post_id`
- index on [`post_id`, `tag_id`], unique