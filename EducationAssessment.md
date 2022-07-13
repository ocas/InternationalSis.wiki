### `EducationAssessment` Data model ###

| Property                           | Type                                                                                               |
| ---------------------------------- | ----------------------------------------------------------------------------------------------     |
| currentSecondaryEducation          | _boolean_                                                                                          |
| collegeDiploma                     | _boolean_                                                                                          |
| universityDegree                   | _boolean_                                                                                          |
| postDegreePostDiploma              | _boolean_                                                                                          |
| ontarioSchool                      | _boolean_                                                                                          |
| basisOfAdmissionCode               | _[nullable] string_ (min 1, max 50)   ([BasisOfAdmissionReason Lookup](basisOfAdmissionReason))    |
| ossdIssueDate                      | _[nullable] string_ date string in format `yyyy-MM-dd`                                             |
| levelOfCompletenessSecondaryType   | _[nullable] string_ (min 1, max 50)   ([LevelOfCompletenessSecondaryType Lookup](levelOfCompletenessSecondaryType))           |
| levelOfCompletenessUniversityType  | _[nullable] string_ (min 1, max 50)   ([LevelOfCompletenessPostSecondaryUniversityType Lookup](levelOfCompletenessPostSecondaryUniversityType))   |
| levelOfCompletenessCollegeType     | _[nullable] string_ (min 1, max 50)   ([LevelOfCompletenessCollegeType Lookup](levelOfCompletenessCollegeType))   |
| levelOfCompletenessPostDegreePostDiplomaType | _[nullable] string_ (min 1, max 50)   ([LevelOfCompletenessPostDegreePostDiplomaType Lookup](levelOfCompletenessPostDegreePostDiplomaType)) |
| applicationAssessmentStatus        | _string_ (min 1, max 50)   ([ApplicationAssessmentStatus lookup](applicationAssessmentStatus))     |
| testCodes                          | Array[0…N] of ([ApplicationAssessmentTestCode](ApplicationAssessmentTestCode))
| created                            | _string_ ISO 8601 Date Formatted String                                                            |
| updated                            | _string_ ISO 8601 Date Formatted String                                                            |
| by                                 | _string_ (min 1, max 255)                                                                          |

**_Example:_**

```JSON
{
  "currentSecondaryEducation": false,
  "collegeDiploma": false,
  "universityDegree": false,
  "postDegreePostDiploma": false,
  "ontarioSchool": false,
  "basisOfAdmissionCode" : "applicantnotindicated",
  "ossdIssueDate" : "2020-01-01",
  "levelOfCompletenessSecondaryType": "notavailable",
  "levelOfCompletenessUniversityType": "notavailable",
  "levelOfCompletenessCollegeType": "inprogress",
  "levelOfCompletenessPostDegreePostDiplomaType": "1yearpostdegree",
  "applicationAssessmentStatus" : "complete",
  "testCodes" : [],
  "created": "2017-12-08T17:19:02.3269001Z",
  "updated": "2017-12-10T11:19:46.6378594Z",
  "by": "Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst",
}
```

***

[Back to Event Data Model list](Data-Models)