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

# REST API
This section describes the REST API endpoints for both the server and the
database.

## Server
The server provides seven REST endpoints for the clients to use all prefixed
with `/api/`. All error messages are sent using the appropriate error code and
the following JSON object:

```json
{
  "error": "Message"
}
```

The endpoints are:

### GET
* `spaces` => There are three possible responses. A 503 Service Unavailable
  response means that the `FenixEDU` API didn't manage to process the request. A
  500 Internal Server Error can happen when the GET request fails, when reading
  the message body fails or when the JSON response fails to be processed. A 200
  Ok response by the API will return all the top level spaces and the following
  JSON response:

  ```json
  [
    {
      "id": "xxxxxxxxxxxxx",
      "name": "Top Level Name"
    },
    {
      "id": "xxxxxxxxxxxxx",
      "name": "Top Level Name"
    },
    {
      "id": "xxxxxxxxxxxxx",
      "name": "Top Level Name"
    }
  ]
  ```

* `id/<id:int>` => The endpoint requires a space `id` to be provided, the same
  `id` given by the `FenixEDU` API. There are four possible responses. A 503
  Service Unavailable response means that the `FenixEDU` API didn't manage to
  process the request. A 404 Not Found response which means that the provided
  `id` isn't in the database. A 500 Internal Server Error can happen when the
  GET request fails, when reading the message body fails or when the JSON
  response fails to be processed. And a 200 Ok response by the API will have the
  following JSON response:

  ```json
  {
    "name": "Space Name",
    "containedSpaces": [
      {
        "id": "***************",
        "name": "Space Name"
      },*
    ],
    "capacity": {
      "normal": 0,
      "exam": 0
    }
  }
  ```

### POST

### DELETE

## Database

# Technologies/Libraries

## Server/Client

## Browser

## Database

# User Interface

## Browser

## Client
