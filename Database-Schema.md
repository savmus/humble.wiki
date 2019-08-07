### users
| Name             | Data Type | Details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| username         | string    | not null, unique, indexed |
| email            | string    | not null, unique, indexed |
| session_token    | string    | not null, unique, indexed |
| password_digest  | string    | not null                  |
| avatar           | string    |                           |
| blog_title       | string    |                           |
| blog_description | string    |                           |
| created_at       | datetime  |                           |
| updated_at       | datetime  |                           |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### posts
| Name              | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| author_id         | integer   | not null, foreign key, indexed |
| title             | string    |                                |
| url               | string    |                                |
| image_url         | string    |                                |
| caption           | string    |                                |
| summary           | text      |                                |
| description       | text      |                                |
| post_status       | string    | not null                       |
| post_type         | string    | not null                       |
| publish_date      | datetime  |                                |
| created_at        | datetime  |                                |
| updated_at        | datetime  |                                |
* index on author_id
* author_id references users

### follows
| Name        | Data Type | Details                        |
|------------ |-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign key, indexed |
| followee_id | integer   | not null, foreign key, indexed |
| created_at  | datetime  |                                |
| updated_at  | datetime  |                                |
* index on user_id
* user_id references users
* index on followee_id
* followee_id references users

### likes
| Name       | Data Type | Details                        |
|------------|-----------|--------------------------------|
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, foreign key, indexed |
| post_id    | integer   | not null, foreign key, indexed |
| created_at | datetime  |                                |
| updated_at | datetime  |                                |
* index on user_id
* user_id references users
* index on post_id
* post_id references posts

### replies
| Name       | Data Type | Details                        |
|------------|-----------|--------------------------------|
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, foreign key, indexed |
| post_id    | integer   | not null, foreign key, indexed |
| body       | text      | not null                       |
| created_at | datetime  |                                |
| updated_at | datetime  |                                |
* index on user_id
* user_id references users
* index on post_id
* post_id references posts

### post_reblogs
| Name           | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| post_id        | integer   | not null, foreign key, indexed |
| reblog_user_id | integer   | not null, foreign key, indexed |
| created_at     | datetime  |                                |
| updated_at     | datetime  |                                |
* index on post_id
* post_id references posts
* index on reblog_user_id
* reblog_user_id references users

### tags
| Name       | Data Type | Details                   |
|------------|-----------|---------------------------|
| id         | integer   | not null, primary key     |
| name       | string    | not null, unique, indexed |
| created_at | datetime  |                           |
| updated_at | datetime  |                           |
* index on name, unique: true

### posts_tags
| Name       | Data Type | Details                        |
|------------|-----------|--------------------------------|
| id         | integer   | not null, primary key          |
| post_id    | integer   | not null, foreign key, indexed |
| tag_id     | integer   | not null, foreign key, indexed |
| created_at | datetime  |                                |
| updated_at | datetime  |                                |
* index on post_id
* post_id references posts
* index on tag_id
* tag_id references tags