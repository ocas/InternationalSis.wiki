### `EducationAssessment` Data model ###

| Property                           | Type                                                                                               |
| ---------------------------------- | ----------------------------------------------------------------------------------------------     |
| campusCode                         | _string_ (min 1, max 4)                                                                            |
| deliveryOption                     | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))                                     |
| programCode                        | _string_ (min 1, max 10)                                                                           |
| startDate                          | _string_ date string in format `yyyy-MM-dd`                                                        |
| intakeId                           | _string_ guid                                                                                      |
| intakeType                         | _string_ ([IntakeType Lookup](educationAssessmentIntakeType))                                                         | 
| programRecommendationReasonCode    | _[nullable] string_ ([ProgramRecommendationReason Lookup](programRecommendationReason))            |
| intakeSisIdentifier                | _[nullable] string_ (min 1, max 100)                                                               |
| currentSecondaryEducation          | _boolean_                                                                                          |
| collegeDiploma                     | _boolean_                                                                                          |
| universityDegree                   | _boolean_                                                                                          |
| ontarioSchool                      | _boolean_                                                                                          |
| basisOfAdmissionCode               | _[nullable] string_ (min 1, max 50)   ([BasisOfAdmissionReason Lookup](basisOfAdmissionReason))    |
| oSSDIssueDate                      | _[nullable] string_ date string in format `yyyy-MM-dd`                                             |
| hasProgramAdmissionRequirements    | _boolean_                                                                                          |
| hasProgramSupplementalRequirements | _boolean_                                                                                          |
| schoolAssessments                  | Array[0..N] of [SchoolAssessment](schoolAssessment)                                                |
| created                            | _string_ ISO 8601 Date Formatted String                                                            |
| updated                            | _string_ ISO 8601 Date Formatted String                                                            |
| by                                 | _string_ (min 1, max 255)                                                                          |

**_Example:_**

```JSON
{
  "campusCode" : "main",
  "deliveryOption" : "fulltime",
  "programCode" : "TSTAD1",
  "startDate" : "2017-01-20",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeType" : "English",
  "programRecommendationReasonCode" : "alternate-offer",
  "intakeSisIdentifier" : "TDQ20391",
  "currentSecondaryEducation": "false",
  "collegeDiploma": "false",
  "universityDegree": "false",
  "ontarioSchool": "false",
  "deliveryOption" : "fulltime",
  "basisOfAdmissionCode" : "applicantnotindicated",
  "oSSDIssueDate" : "2020-01-01",
  "hasProgramAdmissionRequirements": "false",
  "hasProgramSupplementalRequirements": "false",
  "created": "2017-12-08T17:19:02.3269001Z",
  "updated": "2017-12-10T11:19:46.6378594Z",
  "by": "Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst",
}
```

***

[Back to Event Data Model list](Data-Models)