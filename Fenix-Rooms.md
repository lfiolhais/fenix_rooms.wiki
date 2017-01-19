# Introduction
Fenix Rooms is a room management web service for IST using the `FenixEDU` API.
The service allows an administrator to add rooms to the service to be used by
students. Students are shown a list of available rooms and are able to
check-in/out to a particular room.

# System Architecture
The system uses a three tiered system with three layers as shown by the
following image.

![System Architecture](system-architecture.png)

The server and database are separate so that the system has an increase the
modularity. The database/server can be replaced as long as the same REST
endpoints are provided to the server/client. The server supports the the call of
REST endpoints through HTTP. For example, an HTTP call to a GET endpoint will
have the same response as the GET request. All messages sent and received in
REST use the JSON format.

# Technologies/Libraries

## Server/Client

## Browser

## Database

# User Interface

## Browser

## Client
