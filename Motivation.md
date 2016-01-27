# Motivation

Most of the applications created by software engineers out there are quite similar. They consist mainly as an interface between the client-side application, where the user inputs data, and the database, where this data have to be saved, update, removed or used to retrieve other data.

After doing these kind of applications many times, it's possible to notice a similarity in the operations and the entities in a way that it makes it possible to abstract all the entities, models, operations and everything else.

The main objective here, is to abstract these elements so we can input some configurations to the application and it could manage to adapt itself to the changes and set up the server without many effort, both for public or private accesses, through [HTTP requests][http-req] or [Publish/Subscribe pattern][pubsub].

[http-req]: https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_message
[pubsub]: https://en.wikipedia.org/wiki/Publish–subscribe_pattern