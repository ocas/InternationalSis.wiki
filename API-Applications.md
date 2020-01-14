| Method | Related Sis Event                                       | Relative Path                                                                                                    |
| ------ | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| GET    | N/A                                                     | [/api/v1/applications/{number}](#get-apiv1applicationsnumber)                                                    |
| PUT    | *[DeclineProgramSelection](sis-events#outbound-events)  | [/api/v1/applications/{number}/decline-program-selection](#put-apiv1applicationsnumberdeclineprogramselection)   |
| PUT    | *[WaitlistProgramSelection](sis-events#outbound-events) | [/api/v1/applications/{number}/waitlist-program-selection](#put-apiv1applicationsnumberwaitlistprogramselection) |

_*Note: these endpoints can optionally provide a [X-Correlation-Id](sis-api#x-correlation-id-header) header_

#### GET /api/v1/applications/{number} ####

TODO

#### PUT /api/v1/applications/{number}/decline-program-selection ####

Request Body: see [DeclineProgramSelection](declineprogramselection)

#### PUT /api/v1/applications/{number}/waitlist-program-selection ####

Request Body: see [WaitlistProgramSelection](waitlistprogramselection)
