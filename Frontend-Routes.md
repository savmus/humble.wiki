Components:

* Root
  * App
    * NavBar
    * Greeting
    * (main components)

Routes, defined under App, that render the components under Greeting:

* /login
  * SessionForm
* /signup
  * SessionForm
* /dashboard
  * PostIndex
    * PostIndexItem
* /blogs/:user_id
  * BlogComponent
    * PostIndex
      * PostIndexItem
* /blogs/:user_id/edit
  * BlogForm
* /new/:type
  * PostForm
* /edit/:type/:id
  * PostForm
* /explore
  * PostIndex
    * PostIndexItem
* /inbox
  * MessageIndex
    * MessageIndexItem
* /likes
  * PostIndex
    * PostIndexItem
* /following
  * UserIndex
    * UserIndexItem
* /blog/:handle
  * PostIndex
    * PostIndexItem
* /blog/:handle/followers
  * UserIndex
    * UserIndexItem
* /blog/:handle/review
  * PostIndex
    * PostIndexItem