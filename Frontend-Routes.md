Components:

* Root
  * App
    * NavBar
    * SideBar
    * (main components)
    * Footer

Routes, defined under App, that render the components between SideBar and Footer:

* /
  * Home
* /login
  * SessionForm
* /signup
  * SessionForm
* /dashboard
  * PostIndex
    * PostIndexItem
* /:handle
  * BlogComponent
  * PostIndex
    * PostIndexItem
* /new/:type
  * PostForm
* /edit/:id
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