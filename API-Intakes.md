| Method | Related Sis Event | Relative Path                                          |
| ------ | ----------------- | ------------------------------------------------------ |
| GET    | N/A               | [/api/v1/intakes/{code} *](#get-apiv1intakescode)   |
| POST   | N/A               | [/api/v1/intakes](#post-apiv1intakes)                |
| PUT    | N/A               | [/api/v1/intakes/{code} *](#put-apiv1intakescode)    |
| DELETE | N/A               | [/api/v1/intakes/{code} *](#delete-apiv1intakescode) |

#### GET /api/v1/intakes/{code} ####

Request Param: IntakeCode*

Response Body: see [IntakeFull](intakefull)

#### POST /api/v1/intakes ####

Request Body: see [CreateIntake](CreateIntake)

Response Body: see [IntakeFull](intakefull)

#### PUT /api/v1/intakes/{code} ####

Request Param:  IntakeCode* 
Request Body: see [UpdateIntake](UpdateIntake)

Response Body: see [IntakeFull](intakefull)

#### DELETE /api/v1/intakes/{code} ####

Request Param:  IntakeCode*


_**Note:**_ IntakeCode or Code is going to be replaced for intakeSisIdentifier.