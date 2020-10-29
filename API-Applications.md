| Method | Related Sis Event                                       | Relative Path                                                                                                    |
| ------ | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| GET    | N/A                                                     | [/api/v1/applications/{number}](#get-apiv1applicationsnumber)                                                    |
| POST    | *[DeclineProgramSelection](sis-events#outbound-events)  | [/api/v1/applications/{number}/decline-program-selection](#post-apiv1applicationsnumberdeclineprogramselection)   |
| POST    | *[WaitlistProgramSelection](sis-events#outbound-events) | [/api/v1/applications/{number}/waitlist-program-selection](#post-apiv1applicationsnumberwaitlistprogramselection) |
| POST    | *[UpsertProgramRecommendation](sis-events#outbound-events) | [/api/v1/applications/{number}/upsert-program-recommendation](#post-apiviapplicationsnumberupsertprogramrecommendation) |

_*Note: these endpoints can optionally provide a [X-Correlation-Id](IAS-API-HTTP-Endpoints#x-correlation-id-header) header_

#### GET /api/v1/applications/{number} ####

**_[Not Implemented Yet]_**  
Response Body: see [Application](application)

#### POST /api/v1/applications/{number}/decline-program-selection ####

Request Body: see [DeclineProgramSelection](declineprogramselection)

#### POST /api/v1/applications/{number}/waitlist-program-selection ####

Request Body: see [WaitlistProgramSelection](waitlistprogramselection)

#### POST /api/v1/applications/{number}/upsert-program-recommendation ####

Request Body: see [NewProgramRecommendation](newprogramrecommendation)

Response Body: see [Application](application)