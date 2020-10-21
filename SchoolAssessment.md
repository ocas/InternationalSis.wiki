### `SchoolAssessment` Data model ###

| Property                               | Type                                                                                                                          |
| ------------------------------------   | --------------------------------------------------------------------------------------------------------------------------    |
| credentials                            | _[nullable]_ [ApplicantCredential](applicantcredential)                                                                       |
| levelOfCompletenessSecondaryType       | _[nullable] string_ (min 1, max 50)   ([LevelOfCompletenessSecondaryType Lookup](levelOfCompletenessSecondaryType))           |
| levelOfCompletenessPostSecondaryType   | _[nullable] string_ (min 1, max 50)   ([LevelOfCompletenessPostSecondaryType Lookup](levelOfCompletenessPostSecondaryType))   |
| levelOfCompletenessSpecialDegreeType   | _[nullable] string_ (min 1, max 50)   ([LevelOfCompletenessSpecialDegreeType Lookup](levelOfCompletenessSpecialDegreeType))   |
| levelAchievedType                      | _string_ (min 1, max 50)   ([LevelAchievedType Lookup](levelAchievedType))                                                    |
| accreditedInstitution                  | _boolean_                                                                                                                     |
| documentsReviewDate                    | _string_ date string in format `yyyy-MM-dd`                                                                                   |
| applicationAssessmentStatus            | _string_ (min 1, max 50)   ([ApplicationAssessmentStatus lookup](applicationAssessmentStatus))                                |
| gradeSourceType                        | _string_ (min 1, max 50)   ([GradeSourceType Lookup](gradeSourceType))                                                        |
| schoolAssessmentGrades                 | Array[0..N] of [SchoolAssessmentGrade](schoolAssessmentGrade)                                                                 |


**_Example:_**

```JSON
{
  "applicantCredentialId" : "00000000-0000-0000-0000-000000000000",
  "levelOfCompletenessSecondaryType": "notavailable",
  "levelOfCompletenessPostSecondaryType": "inprogress",
  "levelOfCompletenessSpecialDegreeType": "1yearpostdegree",
  "levelAchievedType": "2years",
  "accreditedInstitution": "true",
  "documentsReviewDate" : "2020-01-01",
  "applicationAssessmentStatus" : "complete",
  "gradeSourceType" : "studentregistration"
}
```

***

[Back to Event Data Model list](Data-Models)