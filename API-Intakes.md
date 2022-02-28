| Method | Related Sis Event | Relative Path                                          |
| ------ | ----------------- | ------------------------------------------------------ |
| GET    | N/A               | [/api/v1/intakes/{intakeSisIdentifier} *](#get-apiv1intakesintakeSisIdentifier)   |
| POST   | N/A               | [/api/v1/intakes](#post-apiv1intakes)                |
| PUT    | N/A               | [/api/v1/intakes/{intakeSisIdentifier} *](#put-apiv1intakesintakeSisIdentifier)    |
| PUT    | N/A               | [/api/v1/intakes/{intakeSisIdentifier}/availability-status/{availabilityStatus} *](#availabilitystatus) |
| DELETE | N/A               | [/api/v1/intakes/{intakeSisIdentifier} *](#delete-apiv1intakesintakeSisIdentifier) |

#### GET /api/v1/intakes/{intakeSisIdentifier} ####

Request Param: intakeSisIdentifier*

Response Body: see [IntakeFull](intakefull)

#### POST /api/v1/intakes ####

Request Body: see [CreateIntake](CreateIntake)

Response Body: see [IntakeFull](intakefull)

#### PUT /api/v1/intakes/{intakeSisIdentifier} ####

Request Param:  intakeSisIdentifier 
Request Body: see [UpdateIntake](UpdateIntake)

Response Body: see [IntakeFull](intakefull)

#### <a id="availabilitystatus"/>PUT /api/v1/intakes/{intakeSisIdentifier}/availiability-status/{availabilityStatus} ####

Request Params: intakeSisIdentifier  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[availabilityStatus](intakeavailabilitystatus)

Request Body: N/A

Response Body: see [IntakeFull](intakefull)

#### DELETE /api/v1/intakes/{intakeSisIdentifier} ####

Request Param:  intakeSisIdentifier
