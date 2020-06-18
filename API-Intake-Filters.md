| Method | Related Sis Event | Relative Path                                                                           |
| ------ | ----------------- | --------------------------------------------------------------------------------------- |
| GET    | N/A               | [/api/v1/filter-intakes/{year}/term/{term}](#get-apiv1filterintakes{year}term{term})    |
| PUT    | N/A               | [/api/v1/filter-intakes/{year}/term/{term}](#put-apiv1filterintakes{year}term{term})    |
| DELETE | N/A               | [/api/v1/filter-intakes/{year}/term/{term}](#delete-apiv1filterintakes{year}term{term}) |

#### GET /api/v1/filter-intakes/{year}/term/{term} ####

Request Params:  

| Property         | Type                                        |
| ---------------- | ------------------------------------------- |
| year             | _number_ ([Lookup](applicationcycle))       |
| term             | _string_ ([Lookup](termcode))               |

Response Body: see [IntakeFilter](intakefilter)

#### PUT /api/v1/filter-intakes/{year}/term/{term} ####

Request Params:  

| Property         | Type                                        |
| ---------------- | ------------------------------------------- |
| year             | _number_ ([Lookup](applicationcycle))       |
| term             | _string_ ([Lookup](termcode))               |

Request Body: see [NewIntakeFilterInfo](newintakefilterinfo)

Response Body: see [IntakeFilter](intakefilter)

#### DELETE /api/v1/filter-intakes/{year}/term/{term} ####

Request Params:  

| Property         | Type                                        |
| ---------------- | ------------------------------------------- |
| year             | _number_ ([Lookup](applicationcycle))       |
| term             | _string_ ([Lookup](termcode))               |
