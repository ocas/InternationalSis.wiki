_If you are using the [Sender and Receiver Clients](Sender-Receiver-Clients), you can skip this section._

The IAS API is secured with the OpenID Connect Protocol (OIDC). In order to receive data from the HTTP Endpoint, each call will need to be passed a Bearer Token in the Authorization Header.

You can get a Bearer Token through making an HTTP POST to our OCAS Identity Server
(OIDS). OCAS will provide you information about the location of the OIDS and credentials for development purposes in a separate e-mail.

## Bearer Token Expiry ##

The Bearer Token, once issued, will last only for **1 hour**.  You will need to get a new Bearer Token to make any protected API call requests after the Token expiry has elapsed.  If a request is made with an expired or otherwise invalid Bearer Token, the IAS API will respond with an HTTP 401 error response code.

## How to Get a Bearer Token ##

If you've made it this far, you are acquiring the token on your own. Great! You will
need to craft an HTTP POST as shown below in Step 1.

1. OCAS will provide you with `<base64secret>, <username>, and <password>`, which
should be replaced in the urlencoded params.

   Example Request:
   ```HTTP
   POST /core/connect/token HTTP/1.1
   Host: <OIDS>.ca
   Content-Type: application/x-www-form-urlencoded
   Authorization: Basic <base64secret>
   Cache-Control: no-cache

   username=<username>&password=<password>&grant_type=password&scope=intlsis_api
   ```
   Example Response:
   ```HTTP
   {
     "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ",
     "expires_in": 3600,
     "token_type": "Bearer"
   }
   ```

1. In the above response, 'access_token' is the actual token needed to make further
API calls. When the token is generated, that access_token is valid for
1 hour (3600 seconds), which should be more than enough for any scheduled task or
cronjob, consuming data. You will want to copy/store the value for **access_token**
in a variable, then construct another HTTP Request with the word `Bearer <token_value>`
in the Authorization Header as follows:
   ```HTTP
   GET /api/v1/diagnostics/authorization HTTP/1.1
   Host: <IAS>.ca
   Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
   Accept: application/json
   Cache-Control: no-cache
   ```
   Example Response:
   ```json
   {
     "name": "Partner User",
     "customerCode": "TEST",
     "roles": "Sis"
   }
   ```

You now have a token that you can use for all subsequent IAS API endpoint calls within the Token expiry lifetime.

***

 [<< &nbsp;Getting Started with the IAS API](Getting-Started-with-the-IAS-API) &nbsp;&nbsp;| &nbsp;&nbsp;[Generating code &nbsp;>>](generating-code)