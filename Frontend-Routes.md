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
* `/users/:userId/edit`
  * `EditProfileForm`
* `/post/new`
  * `PostForm`
* `/post/:postId`
  * `PostShow`
* `/post/:postId/edit`
  * `PostForm`

