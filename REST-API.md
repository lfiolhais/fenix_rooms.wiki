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

### GET
* `spaces` => There are three possible responses. A 503 Service Unavailable
  response means that the `FenixEDU` API didn't manage to process the request. A
  500 Internal Server Error can happen when the GET request fails, when reading
  the message body fails or when the JSON response fails to be processed. A 200
  Ok response by the API will return all the top level spaces and the following
  JSON:

  ```json
  [
    {
      "id": String,
      "name": String
    },
    {
      "id": String,
      "name": String
    },
    {
      "id": String,
      "name": String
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
  following JSON:

  ```json
  {
    "name": String,
    "containedSpaces": [
      {
        "id": String,
        "name": String
      }
    ],
    "capacity": {
      "normal": u64
    }
  }
  ```

* `rooms` => The endpoint fetches from the database the list of rooms available.
   There are three possible responses. A 500 Internal Server Error can happen
   when the GET request fails or when reading the message body fails. A 503
   Service Unavailable response means that the database didn't manage to process
   the request. And a 200 Ok response by the API will have the following JSON:

  ```json
  [
    {
      "id": u128,
      "location": String,
      "capacity": u16,
      "fill": u16,
      "fenix_id": u32
    }
  ]
  ```

* `path/<my_path>` => This endpoint allows the user to browse the `FenixEDU` API
  hierarchically (`path/level1/level2/level3/*/leveln`) instead of using `id`.
  For example, to access the room GA2 the URL is
  `path/alameda/pavilhao-central/0/0/ga2`. Keep in mind that this endpoint
  performs one GET request to the `FenixEDU` API per level, therefore the
  response might be slow. Another characteristic to be mindful of is that every
  space doesn't have an unique name and some spaces have an empty string for a
  name. As a result some rooms aren't accessible thorugh this endpoint. To
  support the correct selection of rooms and since URL's don't support unicode
  directly, any accented characters need to be escaped with the following table:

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

  There are three possible responses. A 500 Internal Server error occurs when
  the JSON objects fail to be processed, when a GET request fails or when the
  contents of the body can't be read. A 503 Service Unavailable response means
  that the `FenixEDU` API didn't manage to process the request. A 404 Not Found
  occurs when a name on the path isn't found in the contained spaces of its
  parent. Finally, a 200 Ok response will return the same JSON object as the
  endpoint `id/<id:int>`.

### POST

### DELETE

## Database
