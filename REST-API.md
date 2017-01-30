# REST API
This section describes the REST API endpoints for both the server and the
database. The `FenixEDU` spaces API is also described.

## FenixEDU Spaces API
The `FenixEDU` spaces API has two endpoints:

* `https://fenix.tecnico.ulisboa.pt/api/fenix/v1/spaces/`,
* `https://fenix.tecnico.ulisboa.pt/api/fenix/v1/spaces/<id>`.

The first endpoint returns a vector of all top level spaces.

```json
[ {
  "type" : "CAMPUS",
  "id" : "2448131392438",
  "name" : "Tecnológico e Nuclear"
}, {
  "type" : "CAMPUS",
  "id" : "2448131360897",
  "name" : "Alameda"
}, {
  "type" : "CAMPUS",
  "id" : "2448131360898",
  "name" : "Taguspark"
} ]
```

The second endpoint requires an `id`. The `id` is an unique identifier for a
particular space. A generic space will return a JSON object of the type:

```json
{
  "type" : "BUILDING",
  "id" : "2448131361060",
  "name" : "Pavilhão Central",
  "topLevelSpace" : {
    "type" : "CAMPUS",
    "id" : "2448131360897",
    "name" : "Alameda"
  },
  "containedSpaces" : [ {
    "type" : "FLOOR",
    "id" : "2448131361062",
    "name" : "0",
    "topLevelSpace" : {
      "type" : "CAMPUS",
      "id" : "2448131360897",
      "name" : "Alameda"
    }
  }, {
    "type" : "FLOOR",
    "id" : "2448131361068",
    "name" : "2",
    "topLevelSpace" : {
      "type" : "CAMPUS",
      "id" : "2448131360897",
      "name" : "Alameda"
    }
  }, {
    "type" : "FLOOR",
    "id" : "2448131361065",
    "name" : "1",
    "topLevelSpace" : {
      "type" : "CAMPUS",
      "id" : "2448131360897",
      "name" : "Alameda"
    }
  }, {
    "type" : "FLOOR",
    "id" : "2448131361061",
    "name" : "-1",
    "topLevelSpace" : {
      "type" : "CAMPUS",
      "id" : "2448131360897",
      "name" : "Alameda"
    }
  } ],
  "parentSpace" : {
    "type" : "CAMPUS",
    "id" : "2448131360897",
    "name" : "Alameda"
  }
}
```

There are five `type`s of spaces: "CAMPUS", "BUILDING", "FLOOR", "ROOM" and
"ROOM_SUBDIVISION". A space of type "ROOM" has three additional parameters:

* `capacity` => the maximum number of people for an exam or a class,
* `description` => description of a space,
* `events` => vector of events in that room.

Unfortunately, the data in `FenixEDU`'s database in one campus isn't stored
following the same structure as the two other campi. Therefore, we can't rely on
`type` to assert if a space is a room. As a result, a space is considered a room
when the parameter `containedSpaces` is empty.

## Server
The server provides an abstraction layer over `FenixEDU` Spaces API and the
database. Eight REST endpoints (all prefixed with `/api/`) are provided for the
client to interface with the database and the `FenixEDU` Spaces API. All error
responses (non 200 Ok) are sent using the appropriate error code and the
following JSON object:

```json
{
  "error": "Message"
}
```

### GET<a name="get-server"/>
* `spaces` => Get the all top level spaces from IST.
    * 503 Service Unavailable => The `FenixEDU` API didn't manage to process the
    request.
    * 500 Internal Server Error => The GET request fails, reading the message body
      fails or the JSON response fails to be processed.
    * 200 Ok => Returns all the top level spaces and a JSON of the type:

    ```json
    [
      {
        "id": "2448131360897",
        "name": "Alameda"
      },
      {
        "id": "2448131360898",
        "name": "Taguspark"
      },
      {
        "id": "2448131392438",
        "name": "Tecnológico e Nuclear"
      }
    ]
    ```

    The parameter `id` contains the unique identifier to the space with name
  `name`.

* `id/<id:int>` => Gets the space JSON object with the specified `id`, the same
  `id` given by the `FenixEDU` API.
    * 503 Service Unavailable => The `FenixEDU` API didn't manage to process the
    request.
    * 404 Not Found => The provided `id` isn't in the `FenixEDU` Space API
    database.
    * 500 Internal Server Error => The GET request fails, reading the message body
    fails or the JSON response fails to be processed.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    {
      "name": "Pavilhão de Informática I",
      "containedSpaces": [
        {
          "id": "2448131361136",
          "name": "1"
        },
        {
          "id": "2448131361135",
          "name": "0"
        },
        {
          "id": "2448131361137",
          "name": "2"
        },
        {
          "id": "2448131361138",
          "name": "3"
        },
        {
          "id": "2448131361134",
          "name": "-1"
        }
      ]
    }
    ```

    The parameter `name` contains the name of the space, the parameter
    `containedSpaces` is a vector that lists all spaces contained in `name` with
    their `name` and `id`. The parameter `capacity` shows the maximum number of
    students allowed inside the room. This parameter will only be sent when the
    `capacity` parameter is provided by the `FenixEDU` Space API.

* `rooms` => The endpoint fetches from the database the list of rooms available.
    * 500 Internal Server Error => The GET request fails or reading the message
    body fails.
    * 503 Service Unavailable => The database didn't manage to process the
    request.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    [
      {
        "location": "F2",
        "capacity": 66,
        "fill": 0,
        "fenix_id": 2448131363664
      }
    ]
    ```

    The parameter `capacity` contains the maximum number of students allowed in
    the room at the same time, the parameter `location` has the name of the room,
    the parameter `fill` shows the number of students currently checked-in in the
    room and `fenix-id` has the room unique identifier.

* `path/<my_path>` => This endpoint allows the user to browse the `FenixEDU` API
  hierarchically (`path/level1/level2/level3/*/leveln`) instead of using `id`.
    * 500 Internal Server Error => The JSON objects fail to be processed, a GET
    request fails or the contents of the body can't be read.
    * 503 Service Unavailable => The `FenixEDU` API didn't manage to process the
    request.
    * 404 Not Found => A name on the path isn't found in the contained spaces of
    its parent.
    * 200 Ok => Returns the same type of JSON object as the endpoint
  `id/<id:int>`.

    For example, to access the room GA2 the URL is
    `path/alameda/pavilhao-central/0/0/ga2`. Keep in mind that this endpoint
    performs one GET request to the `FenixEDU` API per level, therefore the
    response might be slow. Another characteristic to be mindful of is that every
    space doesn't have an unique name and some spaces have an empty string for a
    name. As a result some rooms aren't accessible through this endpoint. To
    support portuguese space names and since URL's don't support unicode directly,
    any accented characters need to be escaped with the following table:

    | Char | Escaped Char |
    |------|--------------|
    | ' '  |     '-'      |
    | '/'  |     '_'      |
    | 'á'  |     'a'      |
    | 'à'  |     'a'      |
    | 'ã'  |     'a'      |
    | 'â'  |     'a'      |
    | 'é'  |     'e'      |
    | 'ê'  |     'e'      |
    | 'í'  |     'i'      |
    | 'ó'  |     'o'      |
    | 'ô'  |     'o'      |
    | 'õ'  |     'o'      |
    | 'ú'  |     'u'      |
    | 'ç'  |     'c'      |


* `check_in/<room_id:int>` => Gets the users JSON object checked in at the
  specified `room_id`, the same `id` given by the `FenixEDU` API.
    * 503 Service Unavailable => The database didn't manage to process the
    request.
    * 404 Not Found => The provided `room_id` isn't in the database.
    * 500 Internal Server Error => The GET request fails or reading the message
    body fails.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    {
        "users": [
          "username1",
          "username2"
        ]
    }
    ```

### POST<a name="post-server"/>
* `create_user` => The endpoint creates a user in the database with the provided
  `username` in the body.
    * 400 Bad Request => The `username` wasn't sent.
    * 500 Internal Server Error => The POST request fails or reading the body
    fails.
    * 409 Conflict => The `username` is already present in the database. The JSON
    object returned is of the type:

    ```json
    {
      "error": "user already exists",
      "user": {
        "id": 4,
        "username": "John"
      }
    }
    ```

    * 503 Service Unavailable => The database didn't manage to process the
    request.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    {
      "id": 4,
      "username": "John"
    }
    ```

    The request to the server must be a JSON object of the type:

    ```json
    {
      "username": "John"
    }
    ```

* `create_room` => Creates a room in the database with the specified `fenix_id`,
  `capacity`, `location` and `user_id`. The request to the server must be a
  JSON object of the type:

    ```json
    {
      "location": "C11",
      "capacity": "58",
      "fenix_id": "2448131362449",
      "user_id": "4"
    }
    ```

    The `user_id` parameter is used to verify if the user has admin rights to
    create a room. In this project there is only one administrator and it has
    `user_id = 0`. When a non-zero `user_id` tries to perform this action a 401
    Unauthorized response is sent.

    * 400 Bad Request => One or more required parameters are missing.
    * 500 Internal Server Error => The JSON object processing fails, the POST
    request fails or reading the body fails.
    * 503 Service Unavailable => The database didn't manage to process the
    request.
    * 404 Not Found => The given `fenix_id` isn't a room or doesn't exist in the
    `FenixEDU` database.
    * 409 Conflict => The room specified by `fenix_id` already exists
      in the database.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    {
      "location": "FA2",
      "capacity": 0,
      "fill": 0,
      "fenix_id": 2448131363666
    }
    ```

* `check_in` => This endpoint allows a user to check-in at a certain room inside
  the database with a `room_id` and `user_id`. The JSON object sent must be of
  the type:

    ```json
    {
      "user_id": "2",
      "room_id": "2448131363664"
    }
    ```

    * 400 Bad Request => One or more of the required parameters are missing.
    * 500 Internal Server Error => The POST request fails or reading the body
    fails.
    * 404 Not Found => The `user_id` or `room_id` isn't present in the database.
    * 503 Service Unavailable => The database can't process the request.
    * 409 Conflict => The `user_id` is already checked-in into the room.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    {
      "user_id": 2,
      "room_id": 2448131363664
    }
    ```

### DELETE<a name="delete-server"/>
* `check_out` => This endpoint allows a user to check-out of a certain room
  inside the database with a `room_id` and `user_id`. The JSON object to be sent
  is the same as the one in `POST /api/check_in`.

    * 400 Bad Request => One or more of the required parameters are missing.
    * 500 Internal Server Error => The DELETE request fails or reading the
    response body fails.
    * 404 Not Found => The requested `user_id`, `room_id` pair to be deleted
    doesn't exist.
    * 503 Service Unavailable => The database failed to process the request.
    * 200 Ok => No body is returned.

## Database
The database provides endpoints to create users, rooms, and perform
check-ins/outs. All error responses (non 200 Ok) are sent using the appropriate
error code and the following JSON object:

```json
{
  "error": "Message"
}
```

### GET<a name="get-db"/>
* `rooms` => The endpoint fetches from the database the list of rooms available.
    * 500 Internal Server Error => Database error
    * 200 Ok => Returns a JSON object of the type:

    ```json
    [
      {
        "location": "F2",
        "capacity": 66,
        "fill": 0,
        "fenix_id": 2448131363664
      }
    ]
    ```

    The parameter `capacity` contains the maximum number of students allowed in
    the room at the same time, the parameter `location` has the name of the room,
    the parameter `fill` shows the number of students currently checked-in in the
    room and `fenix-id` has the room unique identifier.

* `checkins/<room_id:int>` => Gets the users JSON object checked in at the
  specified `room_id`, the same `id` given by the `FenixEDU` API.
    * 404 Not Found => The provided `room_id` wasn't found.
    * 500 Internal Server Error => Database error.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    {
        "users": [
          "username1",
          "username2"
        ]
    }
    ```

### POST<a name="post-db"/>
* `users` => Creates a user in the database. The JSON object that should be sent
  is:

    ```json
    {
      "username": "John"
    }
    ```

    * 500 Internal Server Error => Database error
    * 400 Bad Request => `username` parameter wasn't sent
    * 409 Conflict => Username already exists. The JSON object returned is of the
      type:

    ```json
    {
      "error": "user already exists",
      "user": {
        "id": 4,
        "username": "John"
      }
    }
    ```

    * 200 Ok => Returns an object of the type:

    ```json
    {
      "id": 4,
      "username": "John"
    }
    ```

* `rooms` => Creates a room in the database with the specified `fenix_id`,
  `capacity` and `location`. The request to the server must be a JSON object of
  the type:

    ```json
    {
      "location": "C11",
      "capacity": "58",
      "fenix_id": "2448131362449",
    }
    ```

    * 500 Internal Server Error => Database error
    * 400 Bad Request => one or more parameters weren't sent
    * 409 Conflict => `fenix_id` already exists
    * 200 Ok => Returns an object of the type:

    ```json
    {
        "location": "FA2",
        "capacity": 0,
        "fill": 0,
        "fenix_id": 2448131363666
    }
    ```

* `checkins` => This endpoint allows a user to check-in at a certain room inside
  the database with a `room_id` and `user_id`. The JSON object sent must be of
  the type:

    ```json
    {
      "user_id": "2",
      "room_id": "2448131363664"
    }
    ```

    * 400 Bad Request => One or more of the required parameters are missing.
    * 500 Internal Server Error => Database Error
    * 404 Not Found => The `user_id` or `room_id` isn't present in the database.
    * 409 Conflict => The `user_id` is already checked-in into the room, the room
      is full or the room doesn't exist.
    * 200 Ok => Returns a JSON object of the type:

    ```json
    {
      "user_id": 2,
      "room_id": 2448131363664
    }
    ```


### DELETE<a name="delete-db"/>
* `checkins` => This endpoint allows a user to check-out of a certain room
  inside the database with a `room_id` and `user_id`. The JSON object to be sent
  is the same as the one in `POST checkins`.

    * 400 Bad Request => One or more of the required parameters are missing.
    * 500 Internal Server Error => Database error.
    * 404 Not Found => The requested `user_id`, `room_id` pair to be deleted
    doesn't exist.
    * 204 No Content => No body is returned.
