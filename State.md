```js
{
   "entities": {
      "users": {
        "1":{
            "user_id":"1",
            "first_name":"Michael",
            "last_name":"Scott",
            "email":"mscott@dm.com",
            "photo":"assets/images/ms_headshot.png",
            "session_token":"asdfghjkl1234567890",
            "password_digest":"wakeaphfajskdfajkehu283",
            "team":"1",
            "projects":[
              "1",
              "2"
            ],
            "led_projects":[
              "1"
            ],
            "comments":[
              "7",
              "10"
            ],
            "events":[
              "1",
              "3"
            ],
            "events_led":[
              "1"
            ]    
          }
        },
        "projects":{
          "1":{
             "project_id":"1",
              "description":"Develop new sales presentation",
              "lead_id": "1",
              "events": [
                "1",
                "2"
              ],
              "todo_lists":"9"
           }
          },
         "teams":{
           "1":{
            "team_id":"1",
            "lead_id":"1"
            "name":"Management",    
           }
         },
         "events": {
           "1":{
              "event_id":"1",
              "title":"Birthday Party",
              "date":"03/15/2019",
              "start_time":"11:30",
              "end_time":"13:00",
              "notes":"lorem ipsum",
              "user_id":"1",
              "project_id":"1"
            }
          },
         "messages": {
           "1": {
              "message_id":"1",
              "title":"I have an idea",
              "notes":"lorem ipsum",
              "author_id":"1",
              "project_id":"1",
           }
         },
         "comments": {
           "1": {
              "comments_id":"1",
              "notes":"dolor sit amet",
            "message_id":"1"
            "author_id":"2"
          }
        },
        "todoLists": {
          "1":{
            "title":"Party Planning List",
            "body":"lorem ipsum",
            "project_id":"1",
            "user_id":"2",
            "todos": [
              "4",
              "5"
            ]
          }
        }
        "todos": {
          "1":{
             "title":"Pick up cake",
             "due_date":"03/15/2018",
             "notes":"loren",
             "done":"false",
             "todo_list_id":"1",
             "user_id: 2"
          }
        }
    },
    "errors": {
      "login":["Invalid credentials"],
      "empty_field":["Missing a required field"],
    },
    "session": {
       "current_user_id":"6"
    }
  }
```
