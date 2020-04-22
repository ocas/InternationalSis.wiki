| Method | Related Sis Event | Relative Path                                    |
| ------ | ----------------- | ------------------------------------------------ |
| GET    | N/A               | [/api/v1/events/peek](#get-apiv1eventspeek)      |
| PUT    | N/A               | [/api/v1/events/{id}/ack](#put-apiv1eventsidack) |
| POST*  | N/A               | [/api/v1/events](#post-apiv1events)              |

_*Note: The POST endpoint is used by the Sender client provided by ocas. If you
are not using the sender client, it's recommended to use the endpoints directly.
You will have a lot more control, receive object responses, and access to some features/capabilities that
aren't just possible when using the single direction endpoint events._

#### GET /api/v1/events/peek ####

Receive a list of all un-acked events (ordered by EventId).

| Url Query Parameters | Value                                        |
| -------------------- | -------------------------------------------- |
| count                | number greater than 0. Max is 500 at a time. |

**_Example Request:_**

```HTTP
   GET /api/v1/events/peek?count={number} HTTP/1.1
   Host: <ocas-sis-api-environment>
   Content-Type: application/json
   Authorization: Bearer <token received from identity server>
   Cache-Control: no-cache
```

**_Example Response:_**

```json
[
  {
    "id": 1,
    "eventInfo":
    {
      "action": "SomeEventTitle",
      "data": { }
    }
  },
  {
    "id": 4,
    "eventInfo":
    {
      "action": "AnotherEventTitle",
      "data": { }
    }
  },
  {
    "id": 5,
    "eventInfo":
    {
      "action": "CouldBeSameEventTitle",
      "data": { }
    }
  }
]
```

#### PUT /api/v1/events/{id}/ack ####

The ack endpoint is intended to acknowledge the successful retrieval of
the specified event.

| Url Query Parameters | Value                                   |
| -------------------- | --------------------------------------- |
| id                   | the id of the event you are confirming. |

**_Example Request:_**

   ```HTTP
   PUT /api/v1/events/{id}/ack HTTP/1.1
   Host: <ocas-sis-api-environment>
   Content-Type: application/json
   Authorization: Bearer <token received from identity server>
   Cache-Control: no-cache
   ```

**_Example Response:_**

```HTTP
200 (Success)
{
  "operationId": "00000000-0000-0000-0000-000000000000",
  "errors": [
    {
      "code": "string",
      "message": "string"
    }
  ],
  "warnings": [
    {
      "code": "string",
      "message": "string"
    }
  ]
}
```

#### POST /api/v1/events ####

**Don't use this endpoint directly. Instead use the appropriate event
endpoint**

Send an event to OCAS. The action and accompanying data describe
the type of change to be reflected in OCAS International System.

| Request Body | Value                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------- |
| id           | _long_ (Unique for every event. Auto-incrementing ID recommended)                           |
| action       | _string_ ([SisOutboundEventType](sis-events#outbound-events)) - Key                         |
| data         | _variable_ (Refer to [SisOutboundEventType](sis-events#outbound-events) - Data Object Type) |

**_Example:_**

```json
{
  "id": 18,
  "action": "[action name goes here]",
  "data": { }
}
```

**_Example Request:_**

```HTTP
POST /api/v1/events HTTP/1.1
Host: <ocas-sis-api-environment>
Content-Type: application/json
Authorization: Bearer <token received from identity server>
Cache-Control: no-cache
```

**_Example Response:_**

```HTTP
200 (Success)
{
  "operationId": "00000000-0000-0000-0000-000000000000",
  "errors": [
    {
      "code": "string",
      "message": "string"
    }
  ],
  "warnings": [
    {
      "code": "string",
      "message": "string"
    }
  ]
}
```

In the above example, you can see we have 3 [SisInboundEvents](sis-events#inbound-events).
