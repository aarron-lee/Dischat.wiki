# Routes

## HTML
* ``` GET / StaticPagesController#root```

## API Endpoints

### users
* ``` GET /api/users/:id``` - gets user info for id provided
* ``` POST /api/users ``` - sign up
* ``` GET /api/users/chatrooms/``` - gets chatrooms that user is member of

### session
* ``` POST /api/session``` - log in
* ``` DELETE /api/session ``` - logout

### chatrooms
* ``` GET /api/chatrooms/:chatroom_id/users ``` - gets users for a chatroom
* ``` GET /api/chatrooms/:chatroom_id/channels ``` - gets channels for a chatroom
* ``` GET /api/chatrooms/:chatroom_id/channels/:channel_id ``` - gets channel detailed information
* ``` POST /api/chatrooms``` - create chatroom
* ``` DELETE /api/chatrooms/:chatroom_id ``` - delete chatroom
* ``` PATCH /api/chatrooms/:chatroom_id``` - update chatroom

### channels
* ``` GET /api/channels/:chatroom_id ``` - gets channels for a chatroom
* ``` POST /api/channels/:chatroom_id ``` - create a channel
* ``` DELETE /api/channels/:channel_id ``` - delete a channel
* ``` GET /api/channels/:channel_id/messages``` - gets messages for a channel

### messages
* ``` POST /api/messages/channel/:channel_id ``` - create message in a channel
* ``` PATCH /api/messages/:message_id ``` - update message
* ``` DELETE /api/messages/:message_id ``` - delete message

### friends
* ``` GET /api/friends ``` - gets users that are friends of logged in user
* ``` GET /api/friends?pending=false ``` - gets users that are not friends, but have been sent a friend request
* ``` POST /api/friends/:friend_id ``` - creates a friend request to a user
* ``` PATCH /api/friends/approve/:id ``` - approves a friend request

### private_messages
* ``` GET /api/private_messages/:friend_id ``` - gets all messages from logged in user to friend
* ``` POST /api/private_messages/:friend_id ``` - creates a message to friend
* ``` DELETE /api/private_messages/:message_id ``` - deletes a message


## Frontend Routes

* ``` /login ```
* ``` /signup ```
* ``` /chatrooms ```
* ``` /chatrooms/:chatroom_id ```
* ``` /chatrooms/:chatroom_id/channels ```
* ``` /chatrooms/:chatroom_id/channels/:channel_id ```
* ``` /chatrooms/:chatroom_id/channels/:channel_id/messages ```
* ``` /chatrooms/:chatroom_id/channels/:channel_id/messages/new ```
* ``` /chatrooms/:chatroom_id/members ```
* ``` /friends/ ```
* ``` /friends/:friend_id ```
* ``` /friends/:friend_id/private_messages```
