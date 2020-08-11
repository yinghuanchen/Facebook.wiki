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
| `user_first_id`      | integer     |   not null, indexed, foreign key |
| `user_second_id` | integer     |    not null, indexed, foreign key |
| `created_at` | datetime |    not null |
| `updated_at` | datetime   |    not null |
* index on `user_first_id`
* index on `user_second_id` 
* Ensure `user_first_id < user_second_id` to make each relationship unique 
* index on [:user_first_id, :user_second_id], unique: true

## `posts` 
| **column name**        | **data type**          | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key | 
| `body`      | text | not null | 
| `author_id` | integer    |    not null, indexed, foreign key |
| `wall_owner_id` | integer    |    not null, indexed, foreign key |
| `liker_id` | integer    |    not null, indexed, foreign key |
| `created_at` | datetime |    not null |
| `updated_at` | datetime   |    not null |

* `author_id` and `wall_owner_id` references users
* `liker_id` references likes
* index on `author_id`, `wall_owner_id` and `liker_id` 

## `comments` 
| **column name**        | **data type**          | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key | 
| `body`      | text | not null | 
| `post_id` | integer    |    not null, indexed, foreign key |
| `author_id` | integer    |    not null, indexed, foreign key |
| `created_at` | datetime |    not null |
| `updated_at` | datetime   |    not null |

* `post_id` references posts
* `author_id` references users 
* index on `post_id` and `author_id`

## `likes` 
| **column name**        | **data type**          | **details**  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key | 
| `body`      | text | not null | 
| `post_id` | integer    |    not null, indexed, foreign key |
| `user_id` | integer    |    not null, indexed, foreign key |
| `created_at` | datetime |    not null |
| `updated_at` | datetime   |    not null | 

* `post_id` references posts
* `user_id` references users  
* index on [:post_id, :user_id], unique: true