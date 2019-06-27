* `server.js`
* `utils folder`
* * `messageHandler.js` - contains helper functions handshake, message, _addUserNameAndDate

#### server.js

`io.use` - listens for incoming messages, authenticates them with attached tokens and either move on to io.on or sends and authentication error

`.on` - broadcasts authenticated messages

#### messageHandler.js

`handshake` - helper function that decodes and authenticates the passed in token, also adds username from token to message object
`message` - calls _addUsernameAndDate to add name and date to message object and then broadcasts it

`_addUsernameAndDate` - adds the user's name and the current date to the message object 

