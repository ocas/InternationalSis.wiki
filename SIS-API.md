All interaction with the OCAS International Application System (IAS) will be done
through the SISAPI. The SISAPI is secured with the OpenId Protocol. In order to
receive data from the HTTP Endpoint, each call will need to be passed a Bearer Token
in the Authorization Header. Please see the [Authentication and Authorization](authentication-and-authorization)
section to learn how to retrieve a Bearer Token. If you are using the OCAS Supplied
[Sender Client](sender-receiver-clients) or [Receiver Client](sender-receiver-clients),
we have taken care of the work of acquiring a Bearer Token for you.

### SIS Environments ###

OCAS will provide an environment for testing/integration.

Partner(s) can start to integrate with the EXT environment.

| Environment | Endpoint Info                                         |
| ----------- | ----------------------------------------------------- |
| EXT         | https://\<provided-in-separate-documentation>/swagger |
| PROD        | https://\<provided-in-separate-documentation>/swagger |

### Endpoints ###

Accessing the Swagger URL mentioned in the previous section will present you with
a user friendly grouping of REST API Functionality:

1. Applicants
2. Diagnostics
3. Events
4. BinaryDocuments

The table below lists the actions that can be made from each controller and their access
limitation.

_Note that the SISAPI has a maximum request limit of 10MB._

|                 | Method | Event Direction | Access    | Relative Path                                              |
| --------------- | ------ | --------------- | --------- | ---------------------------------------------------------- |
| **Events**      | GET    | OCAS -> Partner | Protected | [/api/v1/events/peek](#get-apiv1eventspeek)                |
|                 | GET    | OCAS -> Partner | Protected | [/api/v1/binary-documents/{id}](#get-apiv1binarydocument)  |
|                 | PUT    | N/A             | Protected | [/api/v1/events/{id}/ack](#put-apiv1eventsidack)           |
| **Diagnostics** | GET    | N/A             | Public    | /api/v1/diagnostics/servertime                             |
|                 | GET    | N/A             | Public    | /api/v1/diagnostics/logging                                |
|                 | GET    | N/A             | Public    | /api/v1/diagnostics/database                               |
|                 | GET    | N/A             | Protected | /api/v1/diagnostics/authorization                          |

Accessing one of the public endpoints will get its respective response back. If
you access one of the Protected endpoints, you will get an 'Authorization denied'
response.

```json
{
  "message": "Authorization has been denied for this request."
}
```

Please see the [Authentication and Authorization](authentication-and-authorization)
section.

You will notice that all events are transmitted to the Partner through the **Peek*
endpoint. This is deliberate, as the payload will contain the event action type and
payload. You can see [available events](sis-events), which must
be individually toggled on individually through configuration by OCAS in order to
start receiving them.

#### POST /api/v1/events ####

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

In the above example, you can see we have 3 [SisInboundEvents](sis-events#inbound-events).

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

#### GET /api/v1/binary-documents/{id} ####

The binary documents endpoint is intended for successful retrieval of
the specified binary document.

| Url Query Parameters | Value                                   |
| -------------------- | --------------------------------------- |
| id                   | the id of the specific binary document. |

**_Example Request:_**

   ```HTTP
   GET /api/v1/binary-documents/{id} HTTP/1.1
   Host: <ocas-sis-api-environment>
   Content-Type: application/json
   Authorization: Bearer <token received from identity server>
   Cache-Control: no-cache
   ```

**_Example Response:_**

```HTTP
200 (Success)
Download Test_File.pdf
```

Objects
-------

If you are developing in .NET you are in luck! OCAS has provided a nuget package
with all of the Class Objects mentioned below. This will let you serialize and
deserialize easily (we recommend using Newtonsoft.Json).

**Nuget Package: [Ocas.International.Sis.Core](https://www.nuget.org/packages/Ocas.International.Sis.Core/)**

`Install-Package Ocas.International.Sis.Core`

**_JSON Serialization/Deserialization_**

We recommend using [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json)
package for serializing and deserializing to the objects. And when using Newtonsoft,
we recommend setting the default converter settings as follows:

```csharp
// This only needs to be set once in your startup code
JsonConvert.DefaultSettings = () => new JsonSerializerSettings
{
    Formatting = Formatting.None,
    ContractResolver = new CamelCasePropertyNamesContractResolver(),
    DateTimeZoneHandling = DateTimeZoneHandling.Utc
};
```

And now to Deserialize or Serialize, please look at the example in [JsonConvert section](https://www.newtonsoft.com/json/help/html/SerializingJSON.htm)