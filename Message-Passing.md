Message passing via websockets is the core concept behind tiples.
[Sente](https://github.com/ptaoussanis/sente)
provides the underlying support for websockets which
[tiples/client.cljs](https://github.com/tiples/welcome/blob/master/src/tiples/client.cljs),
[tiples/server.clj](https://github.com/tiples/welcome/blob/master/src/tiples/server.clj) and
[tiples/users.clj](https://github.com/tiples/welcome/blob/master/src/tiples/users.clj)
build on.

When a message is received by a client or server, a multimethod is used to dispatch it 
using a keyword id that is part of every message. Using multimethods this way makes
program composition reasonably simple, as the client and server logic for each tab need
only use defmethod to receive the messages intended for them.

#Client -> Server

In [contacts/client.cljs.hl](https://github.com/tiples/welcome/blob/master/src/contacts/client.cljs.hl),
the **delete-contact** function is called when a contact is to be deleted.

    (defn delete-contact [contact]
          (tiples/chsk-send! [:contacts/delete {:contact contact}]))

The message is a vector with a keyword id of **:contacts/delete**
and content **{:contact contact}**.

Then in [contacts/server.clj](https://github.com/tiples/welcome/blob/master/src/contacts/server.clj),
**defmethod** is used to intercept and process these messages.

    (defmethod tiples/event-msg-handler :contacts/delete
      [{:as ev-msg :keys [event id ?data ring-req ?reply-fn send-fn]}]
      (let [client-id (:client-id ev-msg)
            contact (:contact ?data)]
        ...
        ))

Note that **client-id** is included in the event holding the message. This
identifies the client which sent the message and can be used to return a response when appropriate.

#Server -> Client

In [tiples/users.clj](https://github.com/tiples/welcome/blob/master/src/tiples/users.clj),
when a **:users/login** message is received which does not contain a valid user name/password,
a **:users/login-error** message is sent back to the client.

    (tiples/chsk-send! client-id [:users/login-error nil])

Then in [tiples/login.cljs.hl](https://github.com/tiples/welcome/blob/master/src/tiples/login.cljs.hl),
**defmethod** is used to intercept and process these messages.

    (defmethod tiples/chsk-recv :users/login-error
               [id ?data]
               ...
               )

In this case, **?data** is nil.

#Server -> All Privileged Users

In [contacts/server.clj](https://github.com/tiples/welcome/blob/master/src/contacts/server.clj),
when a contact has been added, a **:contacts/added** message is sent to all logged-in users
which have access to the contacts tab.

    (users/broadcast! :contacts/added contact)

Clients use **defmethod** to intercept and process these messages 
the same way they intercept and process other message.

    (defmethod tiples/chsk-recv :contacts/added
               [id contact]
               ...
               )
