* Root
  * App
    * NavBar
    * Main Component

Components rendered under the `NavBar` (defined in `App`):
* `/`
  * `Splash & Signup`
    * `SessionForm`
* `/login`
  * `SessionForm`
* `/posts`
  * `PostIndex`
    * `PostForm`
    * `PostIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `PostIndex`
    * `PostIndexItem`
* `/posts/:postId`
  * `PostShow`
* `/posts/:postId/edit`
  * `PostForm`