IAS SIS integration is a modern, event-based messaging solution that at its core provides a secure, RESTful Web API to facilitate two-way communication.  To integrate with the IAS API there is an API specification provided by the API itself using an [OpenAPI](https://github.com/OAI/OpenAPI-Specification/) specification document.  Once authorized, you can retrieve the specification document for the purposes of importing into a development platform and possibly generating code.  A useful tool for this purpose is the [OpenAPI Generator](https://github.com/OpenAPITools/openapi-generator)

The IAS API hosts a number of HTTP endpoints used for exchanging different types of data.  To understand the different endpoints and their usage see [SIS API HTTP Endpoints](SIS-API).  

In order to communicate with the IAS API, it is necessary to authenticate with the API.  The authentication process provides a secure token (Bearer Token) that ensures calls to the IAS API endpoints are made by an authorized client.  For more information on this process, see [Authorization and Authentication](authentication-and-authorization).

Applicant and College data are exchanged using events which must adhere to certain structural requirements.  The definition and usage of these events is defined in [SIS Events](SIS-Events).

For colleges that will not be in a position to use the IAS API directly, OCAS provides clients that can be run on-premises to synchronize event data into/out of a local staging database.  For more information on these clients, see [Sender/Receiver Clients](Sender-Receiver-Clients).