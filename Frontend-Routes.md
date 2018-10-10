* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App` will render components in between `NavBar` and `Footer`.

* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `users/:userId`
   * `ProfileComponent`
      * `ListsComponent`
      * `TeamsComponent`
      * `ProjectsComponent`