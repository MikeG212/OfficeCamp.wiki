* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

* `Main`
   * `/`
      * `Splash`
   * `/login`
      * `SessionForm`
   * `/signup`
      * `SessionForm`
   * `/users/:userId`
      * `ProfileComponent`
         * `TeamsComponent`
         * `ProjectsComponent`

   * `/teams/:teamId
      * `TeamMemberIndex`
         * `TeamMemberIndexItem`
      * `MessageBoardComponent`
      * `ListsComponent`
      * `EventsComponent`

    * `/projects/:projectId
      * `ProjectMemberIndex`
         * `ProjectMemberIndexItem`
      * `MessageBoardComponent`
      * `ListsComponent`
      * `EventsComponent`

    * `/events/:eventId
      * `EventsIndex`
         * `EventsIndexItem`
            * `InviteeIndex`
    * `/events/new`
      * `EventForm`
    * `/events/:eventId/edit`
      * `EventForm`
    * `/events/:eventId`
      * `EventShow`

    * `/lists/:userId
      * `ListIndex`
         * `ListIndexItem`
            * `TasksIndexItem`
    * `/lists/:listId`
      * `ListShow`
    * `/lists/new`
      * `ListForm`
    * `/list/:listId/edit`
      * `ListForm`

    * `/messages/new`
      * `MessageForm`
    * `/messages/:messageId`
      * `MessageShow`
    * `/messages/:messageId/edit`
      * `MessageForm`
    * `/messages`
      * `MessageIndex`
  
    * `/comments/new`
      * `CommentForm`
    * `/comments/:commentId`
      * `CommentShow`
    * `/comments/:commentId/edit`
      * `CommentForm`
    * `/comments`
      * `CommentIndex`

    * `/tasks/new`
      * `CommentForm`
    * `/tasks/:taskId`
      * `tasksShow`
    * `/tasks/:taskId/edit`
      * `TaskForm`
    * `/tasks`
      * `TasksIndex`