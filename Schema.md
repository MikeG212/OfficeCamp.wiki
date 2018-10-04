## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

---

## `orgs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id`      | integer    | foreign key, not null, indexed, unique
`name`      | string    | not null, unique

## `projects`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`org_id` | integer    | foreign key, not null
`name`      | string    | not null, unique
`description`      | string    | not null, unique
`lead_id`      | integer    | foreign key, not null, indexed, unique

## `project_users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`team_member_id `      | integer    | foreign key, not null, indexed
`project_id `      | integer    | foreign key, not null, indexed



## `teams`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`team_member_id `      | integer    | foreign key, not null, indexed, unique
`lead_id `      | integer    | foreign key, not null, indexed, unique
`name`      | string    | not null, unique

## `team_users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `      | integer    | foreign key, not null, indexed
`team_id `      | integer    | foreign key, not null, indexed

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

## `user_events`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `      | integer    | foreign key, not null, indexed
`event_id `      | integer    | foreign key, not null, indexed

## `messages`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `      | integer    | foreign key, not null, indexed
`org_id` | integer    | foreign key, not null
`project_id` | integer    | foreign key, not null
`name`      | string    | not null
`description`      | string    | not null, unique

## `comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`author_id `      | integer    | foreign key, not null, indexed
`message_id` | integer    | foreign key, not null, indexed
`body`      | text    | not null

---

## `tasks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`owner_id `      | integer    | foreign key, not null, indexed
`list_id `      | integer    | foreign key, not null, indexed
---

## `todo_list_subscribers`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`subscriber_id `      | integer    | foreign key, not null, indexed
`list_id `      | integer    | foreign key, not null, indexed

## `todo_list_subscribers`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`subscriber_id `      | integer    | foreign key, not null, indexed
`list_id `      | integer    | foreign key, not null, indexed

## `user_todos`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `      | integer    | foreign key, not null, indexed
`list_id `      | integer    | foreign key, not null, indexed

## `todo_lists`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `      | integer    | foreign key, not null, indexed
`name`      | string    | not null
`description`      | string    | not null, unique