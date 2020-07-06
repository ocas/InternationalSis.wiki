| Method | Related Sis Event                                            | Relative Path                                                                  |
| ------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| GET    | N/A                                                          | [/api/v1/applicants/{number}](#get-apiv1applicantsnumber)                      |
| PUT    | *[UpdateApplicantCollegeDetails](sis-events#outbound-events) | [/api/v1/applicants/{number}/student-id](#put-apiv1applicantsnumberstudent-id) |

_*Note: these endpoints can optionally provide a [X-Correlation-Id](sis-api#x-correlation-id-header) header_

#### GET /api/v1/applicants/{number} ####

**_[Not Implemented Yet]_**  
Response Body: see [Applicant](applicant)

#### GET /api/v1/applicants/{number}/student-id ####

Request Body: see [ApplicantCollegeDetails](applicantcollegedetails)
