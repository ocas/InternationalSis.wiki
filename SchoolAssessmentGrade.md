### `SchoolAssessmentGrade` Data model ###

| Property                                | Type                                          |
| -----------------------------------     | ------------------------------------------    |
| originalCourseTitle                     | _string_   (min 1, max 255)                   |
| originalCourseCode                      | _string_   (min 1, max 10)                    |
| originalGrade                           | _string_   (min 1, max 10)                    |
| completionDate                          | _string_ date string in format `yyyy-MM-dd`   |
| collegeEligibilityCourseCode            | _string_   (min 1, max 50)                    |
| collegeEligibilityCourseDescription     | _string_   (min 1, max 256)                   |
| convertedEquivalentGrade                | _string_   (min 1, max 10)                    |
| courseCredit                            | _string_   (min 1, max 10)                    |
| gradeSourceCode                         | _string_   (min 1, max 50)   ([GradeSourceType Lookup](gradeSourceType)) |
| gradeType                         | _string_   (min 1, max 50)   ([GradeType Lookup](gradeType))                   |

**_Example:_**

```JSON
{
  "originalCourseTitle" : "English",
  "originalCourseCode": "EN123",
  "originalGrade": "67",
  "completionDate": "2020-01-01",
  "collegeEligibilityCourseCode": "ENG4C",
  "collegeEligibilityCourseDescription": "My english course details",
  "convertedEquivalentGrade" : "65",
  "courseCredit" : "1.0",
  "gradeSourceCode": "studentregistration",
  "gradeType": "final"
}
```

***

[Back to Event Data Model list](Data-Models)