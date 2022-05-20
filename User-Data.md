## URL
`https://Personal-Stickies.stevesgreatness.repl.co/api/users/:user`

## Response Data
### Keys
```JSON
{
  "user": {
    "id": 54321,
    "name": "example"
  },
  "stickies": [
    {
      "topic_ID": 604367,
      "topic_NAME": "Personal Stickies",
      "topic_OWNER": "Steve0Greatness"
    }
  ]
}
```
___user___  
This key is the key that contains user data

__id__  
The Scratch User ID of the user.

__name__  
The Username of the user with the case being correct.

___stickies___  
An array(list) of all stickies made by the user, each element of this array is an object(dictionary).

__topic_ID__  
The ID of the topic.

__topic_NAME__  
The title of the topic.

__topic_OWNER__  
The Original Poster(OP) of the topic.