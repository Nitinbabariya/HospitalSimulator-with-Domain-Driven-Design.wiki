API uses inmemory event store for storing the domain events and also for read model which is used for executing the queries.

## Application: 
A .net core console application which provided an interface to interact with command and query services.
It exposes an application level model to client as a contract instead of exposing domain model.

## Client:
A client is a simple program which seeds the API with default resources and registered few customers. 




