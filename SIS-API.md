Moved to [IAS API HTTP Endpoints](IAS-API-HTTP-Endpoints)

All interaction with OCAS' International Application System (IAS) will be done
through the IAS API. The IAS API is secured with the OpenID Connect Protocol (OIDC). In order to
receive data from the HTTP Endpoint, each call will need to be passed a Bearer Token
in the Authorization Header. Please see the [Authentication and Authorization](authentication-and-authorization)
section to learn how to retrieve a Bearer Token. If you are using the OCAS Supplied
[Sender Client](sender-receiver-clients) or [Receiver Client](sender-receiver-clients),
we have taken care of the work of acquiring a Bearer Token for you.

### IAS API Environments ###

OCAS will provide an environment for testing/integration.

Partner(s) can start to integrate with the EXT environment.

| Environment | Endpoint Info                                         |
| ----------- | ----------------------------------------------------- |
| EXT         | https://\<provided-in-separate-documentation>/swagger |
| PROD        | https://\<provided-in-separate-documentation>/swagger |

### Endpoints ###

Accessing the Swagger URL mentioned in the previous section will present you with
a user friendly grouping of API Functionality:

| Area                                    | Root Path                     | Access           |
| --------------------------------------- |------------------------------ | ---------------- |
| [Applicants](api-applicants)            | /api/v1/applicants/...        | Protected        |
| [Applications](api-applications)        | /api/v1/applications/...      | Protected        |
| [BinaryDocuments](api-binary-documents) | /api/v1/binary-documents/...  | Protected        |
| [Diagnostics](api-diagnostics)          | /api/v1/diagnostics/...       | Public/Protected |
| [Events](api-events)                    | /api/v1/events/...            | Protected        |
| [IntakeFilters](api-intake-filters)     | /api/v1/intake-filters/...    | Protected        |
| [Intakes](api-intakes)                  | /api/v1/intakes/...           | Protected        |
| [Offers](api-offers)                    | /api/v1/offers/...            | Protected        |
| [Programs](api-programs)                | /api/v1/programs/...          | Protected        |

_Note that the IAS API has a maximum request limit of 10MB._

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

### X-Correlation-Id Header ###

Certain endpoints have an optional X-Correlation-Id header which can be passed.

> X-Correlation-Id: <any string up to 255 in length, and has not already been used>

This identifier is optional, and is used to uniquely identify an event. It's not the
identifier for entity within the event, but rather a transient identifier used to help
ensure idempotency (if your system needs to consider this). If you provide a X-Correlation-Id
than it should be unique, and never used again.

## Objects ##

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