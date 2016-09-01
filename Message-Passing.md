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

#Server -> Client

#Server -> All Clients

#Server -> All Privileged Users
