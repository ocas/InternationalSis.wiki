### `SchoolAssessment` Data model ###

| Property                               | Type                                                                                                                          |
| ------------------------------------   | --------------------------------------------------------------------------------------------------------------------------    |
| credential                            | _[nullable]_ [ApplicantCredential](applicantcredential)                                                                       |
| levelAchievedType                      | _string_ (min 1, max 50)   ([LevelAchievedType Lookup](levelAchievedType))                                                    |
| accreditedInstitution                  | _boolean_                                                                                                                     |
| documentsReviewDate                    | _string_ date string in format `yyyy-MM-dd`                                                                                   |
| gradeSourceType                        | _string_ (min 1, max 50)   ([GradeSourceType Lookup](gradeSourceType))                                                        |
| schoolAssessmentGrades                 | Array[0..N] of [SchoolAssessmentGrade](schoolAssessmentGrade)                                                                 |


**_Example:_**

```JSON
{
  "applicantCredentialId" : "00000000-0000-0000-0000-000000000000",
  "levelAchievedType": "2years",
  "accreditedInstitution": "true",
  "documentsReviewDate" : "2020-01-01",
  "applicationAssessmentStatus" : "complete",
  "gradeSourceType" : "studentregistration"
}
```

***

[Back to Event Data Model list](Data-Models)