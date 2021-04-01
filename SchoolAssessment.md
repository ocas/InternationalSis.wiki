### `SchoolAssessment` Data model ###

| Property                               | Type                                                                                                                          |
| ------------------------------------   | --------------------------------------------------------------------------------------------------------------------------    |
| schoolAssessmentGrades                 | Array[0..N] of [SchoolAssessmentGrade](schoolAssessmentGrade)                                                                 |


**_Example:_**

```JSON
{
  "schoolAssessmentGrades": [
    {
      "originalCourseTitle" : "English",
      "originalCourseCode": "EN123",
      "originalGrade": "67",
      "completionDate": "2020-01-01",
      "collegeEligibilityCourseCode": "ENG4C",
      "collegeEligibilityCourseDescription": "My english course details",
      "convertedFinalGrade" : "65",
      "courseCredit" : "1.0",
      "gradeSourceType": "studentregistration"
    }
  ]
}
```

***

[Back to Event Data Model list](Data-Models)