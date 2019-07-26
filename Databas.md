### users
| Name            | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique, indexed |
| email           | string    | not null, unique, indexed |
| session_token   | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| created_at      | datetime  |                           |
| updated_at      | datetime  |                           |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### blogs
| Name       | Data Type| Details                        |
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| user_id    | integer  | not null, foreign key, indexed |
| title      | string   | not null                       |
| handle     | string   | not null, unique, indexed      |
| created_at | datetime |                                |
| updated_at | datetime |                                |
* index on user_id
* user_id references users
* index on handle, unique: true

### posts
| Name              | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| blog_id           | integer   | not null, foreign key, indexed |
| author_id         | integer   | not null, foreign key, indexed |
| text_title        | string    |                                |
| photo_url         | string    |                                |
| photo_caption     | text      |                                |
| quote_body        | text      |                                |
| quote_source      | string    |                                |
| link_url          | string    |                                |
| link_title        | string    |                                |
| link_summary      | text      |                                |
| link_description  | text      |                                |
| chat_title        | string    |                                |
| chat_body         | text      |                                |
| audio_link        | string    |                                |
| audio_description | text      |                                |
| video_embed_code  | string    |                                |
| reblog_post_id    | integer   |                                |
| post_status       | string    |                                |
| post_type         | string    |                                |
| publish_date      | datetime  | not null                       |
| created_at        | datetime  |                                |
| updated_at        | datetime  |                                |
* index on blog_id
* blog_id references blogs
* index on author_id
* author_id references users

### follows
| Name       | Data Type | Details                        |
|------------|-----------|--------------------------------|
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, foreign key, indexed |
| blog_id    | integer   | not null, foreign key, indexed |
| created_at | datetime  |                                |
| updated_at | datetime  |                                |
* index on user_id
* user_id references users
* index on blog_id
* blog_id references blogs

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
| reblog_blog_id | integer   | not null, foreign key, indexed |
| created_at     | datetime  |                                |
| updated_at     | datetime  |                                |
* index on post_id
* post_id references posts
* index on reblog_blog_id
* reblog_blog_id references blogs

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