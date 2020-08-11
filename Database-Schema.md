## `users`
| **column name**        | **data type**          | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string     |   not null, indexed, unique |
| `email` | string     |    not null, indexed, unique |
| `gender` | string     |    not null |
| `password_digest` | string     |    not null |
| `session_token` | string     |    not null, indexed, unique |
| `created_at` | datetime |    not null |
| `updated_at` | datetime   |    not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true` 

## `user_relationships` 
| **column name**        | **data type**          | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_first_id`      | integer     |   not null, indexed |
| `user_second_id` | integer     |    not null, indexed |
| `created_at` | datetime |    not null |
| `updated_at` | datetime   |    not null |
* index on `user_first_id`
* index on `user_second_id` 
* Ensure `user_first_id < user_second_id` to make each relationship unique 

## `Posts` 
| **column name**        | **data type**          | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key | 
| `body`      | text | not null | 
| `authot_id` | integer    |    not null, indexed |
| `created_at` | datetime |    not null |
| `updated_at` | datetime   |    not null |
* `author_id` references users
* index on `author_id`