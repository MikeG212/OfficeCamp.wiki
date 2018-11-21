## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`first_name` | string    | not null
`last_name` | string    | not null

* index on `email, unique: true`
* index on `session_token, unique: true`
---

## `transactions`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id`      | integer    | not null
`symbol`      | string    | not null
`shares`      | integer    | not null
`time`      | datetime    | not null
`created_at`      | datetime    | not null
`updated_at`      | datetime    | not null

* `user_id` references `users`
* index on :user_id

* index on :time

---

## `project_users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`team_member_id `      | integer    | foreign key, not null, indexed
`project_id `      | integer    | foreign key, not null, indexed

* joins table for `projects` and `users`
* index on `team_member_id`
* index on `project_id`
* `team_member_id` references `users`
* `project_id` references `projects`

---

## `teams`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`lead_id `      | integer    | foreign key, not null, indexed, unique
`name`      | string    | not null, unique
`description`      | text    | not null

* index on `lead_id, unique: true`
* `team_member_id` references `users`
* `lead_id` references `users`

---

## `team_users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`team_member_id `      | integer    | foreign key, not null, indexed
`team_id `      | integer    | foreign key, not null, indexed

* joins table for `teams` and `users`
* index on `team_member_id, unique: true`
* index on `team_id`
* `team_member_id` references `users`
* `project_id` references `projects`

---

## `events`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `      | string    | not null
`description `      | body    | not null
`date` | date   | not null
`time` | time    | not null
`location` | string    | not null
`lead_id `      | integer    | foreign key, not null, indexed, unique

index on `lead_id`
`lead_id` references `users`

---

## `user_events`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`invitee_id `      | integer    | foreign key, not null, indexed
`event_id `      | integer    | foreign key, not null, indexed

* joins table for `events` and `users`
* index on `invitee_id`
* index on `event_id`
* `invitee_id` references `users`
* `event_id` references `event`
---

## `messages`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`author_id `      | integer    | foreign key, not null, indexed
`name`      | string    | not null
`description`      | string    | not null, unique

* index on `author_id`
* `author_id` references `users`

---

## `comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`author_id `      | integer    | foreign key, not null, indexed
`message_id` | integer    | foreign key, not null, indexed
`body`      | text    | not null

* index on `author_id`
* index on `message_id`
* `author_id` references `users`
* `message_id` references `messages`

---

## `tasks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`owner_id `      | integer    | foreign key, not null, indexed
`list_id `      | integer    | foreign key, not null, indexed
`completed `      | boolean    | not null

* index on `owner_id`
* index on `list_id`
* `owner_id` references `users`
* `list_id` references `todo_lists`

---
## `todo_lists`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `      | integer    | foreign key, not null, indexed
`name`      | string    | not null
`description`      | string    | not null, unique

* index on `user_id`
* `user_id` references `users`
---

## `todo_list_subscribers`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`subscriber_id `      | integer    | foreign key, not null, indexed
`list_id `      | integer    | foreign key, not null, indexed

* joins table for `todo_lists` and `users`
* index on `user_id`
* index on `list_id`
* `user_id` references `users`
* `list_id` references `todo_lists`

---

## `task_assignees`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `      | integer    | foreign key, not null, indexed
`task_id `      | integer    | foreign key, not null, indexed

* joins table for `tasks` and `users`
* index on `user_id`
* index on `task_id`
* `user_id` references `users`
* `task_id` references `tasks`
---
