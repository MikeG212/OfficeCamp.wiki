```js
{
   "entities": {
      "users": {
        "1":{
            "id":"1",
            "firstName":"Michael",
            "lastName":"Scott",
            "email":"mscott@dm.com",
            "photo":"assets/images/ms_headshot.png",
            "sessionToken":"asdfghjkl1234567890",
            "passwordDigest":"wakeaphfajskdfajkehu283",
            "team":"1",
            "projects":[
              "1",
              "2"
            ],
            "ledProjects":[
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
            "eventsLed":[
              "1"
            ]    
          }
        },
        "projects":{
          "1":{
             "id":"1",
              "description":"Develop new sales presentation",
              "leadId": "1",
              "events": [
                "1",
                "2"
              ],
              "todoLists":"9"
           }
          },
         "teams":{
           "1":{
              "id":"1",
              "leadId":"1"
              "name":"Management",    
           }
         },
         "events": {
           "1":{
              "id":"1",
              "title":"Birthday Party",
              "date":"03/15/2019",
              "startTime":"11:30",
              "endTime":"13:00",
              "notes":"lorem ipsum",
              "userId":"1",
              "projectId":"1"
            }
          },
         "messages": {
           "1": {
              "id":"1",
              "title":"I have an idea",
              "notes":"lorem ipsum",
              "authorId":"1",
              "projectId":"1",
           }
         },
         "comments": {
           "1": {
              "id":"1",
              "notes":"dolor sit amet",
              "messageId":"1"
              "authorId":"2"
          }
        },
        "todoLists": {
          "1":{
            "id":"1"
            "title":"Party Planning List",
            "body":"lorem ipsum",
            "projectId":"1",
            "userId":"2",
            "todos": [
              "4",
              "5"
            ]
          }
        }
        "todos": {
          "1":{
             "title":"Pick up cake",
             "dueDate":"03/15/2018",
             "notes":"loren",
             "done":"false",
             "todoListId":"1",
             "userId: 2"
          }
        }
    },
    "errors": {
      "login":["Invalid credentials"],
      "emptyField":["Missing a required field"],
    },
    "session": {
       "currentUserId":"6"
    }
  }
```
