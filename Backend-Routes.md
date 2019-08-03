## HTML

* GET / StaticPagesController#root

## API Endpoints

### users
* POST /api/users -sign up
* GET /api/users -returns list of users
* GET /api/users/:id -returns specific user
* PATCH /api/users/:id -update user
* DELETE /api/users/:id -delete user

### session
* POST /api/session -log in
* DELETE /api/session -log out

### posts
* POST /api/users/:id/posts -create new post
* GET /api/users/:id/posts -returns list of user post
* GET /api/posts -returns list of all posts
* GET /api/posts/:id -returns specific post
* PATCH /api/posts/:id -update post
* DELETE /api/posts/:id -delete post

### follows
* POST /api/blogs/:id/follows -create new follow
* DELETE /api/blogs/:id/follows -delete follow

### likes
* POST /api/posts/:id/likes -create new like
* DELETE /api/posts/:id/likes -delete like

### replies
* POST /api/posts/:id/replies -create new reply
* PATCH /api/posts/:id/replies -update reply
* DELETE /api/posts/:id/replies -delete reply

### tags
* POST /api/tags -create new tag
* DELETE /api/tags/:id -delete tag