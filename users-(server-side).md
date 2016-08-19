[users.clj source](https://github.com/tiples/welcome/blob/master/src/clj/tiples/users.clj)

The users namespace defines two record types, user and session, where users have names and passwords and sessions have client ids and names. Users are accessible by name; sessions are accessible by both name and client id. Client ids identify web socket channels, so messages are sent and received via the channel identified by the client id. Additionally, when a web socket is opened, a unique client id is created and when it is closed notice is given for that client id.

Logging in is the same as creating a session, which connects a user to a client id. Logging out, conversely, means that the session is dropped.

Client ids and users have a one-to-one relationship. So logging in via a different web socket will close the old session as well as creating a new one.

When the login status of a client changes, notice is sent to all users. And when a login attempt fails, notice of the failure is sent as well, but only to the user attempting to log in.

The server-side api for users is just two functions:
* get-session-user, which takes a client id and returns a user or nil, and
* broadcast!, which takes a message id and message data and sends the message to all logged in users. This is in contrast to tiples.core/broadcast!, which sends a message to all clients.

In addition, the users and sessions atoms can also be updated when replacing a user or session with an updated value through the use of swap!.