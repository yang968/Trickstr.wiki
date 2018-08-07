* Root
  * App
    * NavBar
    * Main Component

Components rendered under the `NavBar` (defined in `App`):
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/posts`
  * `PostIndex`
    * `PostIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `PostIndex`
    * `PostIndexItem`
* `/posts/new`
  * `PostForm`
* `/posts/:postId`
  * `PostShow`
* `/posts/:postId/edit`
  * `PostForm`