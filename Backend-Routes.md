## HTML

* GET / StaticPagesController#root

## API Endpoints

### users
* POST /api/users -sign up

### session
* POST /api/session -log in
* DELETE /api/session -log out

### blogs
* POST /api/blogs -create new blog
* GET /api/blogs -returns list of blogs
* GET /api/blogs/:id -returns specific blog
* PATCH /api/blogs/:id -update blog
* DELETE /api/blogs/:id -delete blog

### posts
* POST /api/blogs/:id/posts -create new post
* GET /api/blogs/:id/posts -returns list of posts
* PATCH /api/blogs/:id/posts/:id -update post
* DELETE /api/blogs/:id/posts/:id -delete post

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