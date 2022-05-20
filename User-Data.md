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
#### user
This key is the key that contains user data

##### id
The Scratch User ID of the user.

##### name
The Username of the user with the case being correct.

#### stickies
An array(list) of all stickies made by the user, each element of this array is an object(dictionary).

##### topic_ID
The ID of the topic.

##### topic_NAME
The title of the topic.

##### topic_OWNER
The Original Poster(OP) of the topic.