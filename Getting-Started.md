IAS SIS integration is a modern, event-based messaging solution that at its core provides a secure, Web API to facilitate two-way communication.  

Depending on your college's technology stack and development team you may have a preference on the technical approach to connect to the API.  For teams familiar with writing code to invoke APIs, direct communication is recommended.  If your team is stronger writing direct database queries (SQL) then OCAS offers sender and receiver clients that connect to the API on your behalf storing events in a local database.

## Are you comfortable with calling HTTP API Endpoints? ##

* If yes, then please continue to our [IAS API HTTP Endpoints](IAS-API-HTTP-Endpoints) section.
* If no, and you are more comfortable working with data in PL/SQL or T/SQL, then using our [Sender/Receiver Clients](Sender-Receiver-Clients) is better.

## IAS API HTTP Endpoints ##

To integrate with the IAS API there is an API specification provided by the API itself using an [OpenAPI](https://github.com/OAI/OpenAPI-Specification/) specification document.  Once authorized, you can retrieve the specification document for the purposes of importing into a development platform and possibly generating code.  Some examples of useful tools for this purpose are: [OpenAPI Generator](https://github.com/OpenAPITools/openapi-generator), [Swagger Codegen](https://swagger.io/tools/swagger-codegen/) and [NSwag (.NET)](https://github.com/RicoSuter/NSwag).

The IAS API hosts a number of HTTP endpoints used for exchanging different types of data.  To understand the different endpoints and their usage see [SIS API HTTP Endpoints](IAS-API-HTTP-Endpoints).  

## Authentication and Authorization ## 

In order to communicate with the IAS API, it is necessary to authenticate with the API.  The authentication process provides a secure token (Bearer Token) that ensures calls to the IAS API endpoints are made by an authorized client.  For more information on this process, see [Authorization and Authentication](authentication-and-authorization).

## SIS Integration Event Model ##

Applicant and College data are exchanged using events which must adhere to certain structural requirements.  The definition and usage of these events is defined in [SIS Events](SIS-Events).


***
WORK IN PROGRESS

1. Introduction
1. **Getting Started**
1. Get access to the IAS API
1. Set up your development environment
1. Get your first event
1. Dive into the Endpoints and Events
1. Additional implementation considerations

<< Previous item | Next item >>

