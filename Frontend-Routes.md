### Components
* Root
  * App
    * Top Navbar
    * Left Navbar
    * Main
    * Footer

### Auth Routes
* `/signup`
  * `SessionForm`
* `/login`
  * `SessionForm`

### Protected Routes
* `/index` 
  * `PostIndex`
    * `PostIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `PostIndex`
    * `PostIndexItem`
* `/post/new`
  * `PostForm`
* `/post/:postId`
  * `PostShow`
* `/post/:postId/edit`
  * `PostForm`

