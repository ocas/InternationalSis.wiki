| Method | Related Sis Event | Relative Path                                          |
| ------ | ----------------- | ------------------------------------------------------ |
| GET    | N/A               | [/api/v1/programs/{code}](#get-apiv1programs{code})    |
| POST   | N/A               | [/api/v1/programs](#post-apiv1programs)                |
| PUT    | N/A               | [/api/v1/programs/{code}](#put-apiv1programs{code})    |
| DELETE | N/A               | [/api/v1/programs/{code}](#delete-apiv1programs{code}) |

#### GET /api/v1/programs/{code} ####

Request Param: ProgramCode

Response Body: see [ProgramFull](programfull)

#### POST /api/v1/programs ####

Request Body: see [CreateProgram](CreateProgram)

Response Body: see [ProgramFull](programfull)

#### PUT /api/v1/programs/{code} ####

Request Param:  ProgramCode  
Request Body: see [UpdateProgram](UpdateProgram)

Response Body: see [ProgramFull](programfull)

#### DELETE /api/v1/programs/{code} ####

Request Param:  ProgramCode