### `IntakeFilter` Data model ###

| Property                | Type                                                |
| ----------------------- | --------------------------------------------------- |
| version                 | _number_                                            |
| isActive                | _boolean_                                           |
| skipForExistingStudents | _boolean_                                           |
| skipForStudyPermit      | _boolean_                                           |
| skipForEnglishPlus      | _boolean_                                           |
| skipForDeferral         | _boolean_                                           |
| rules                   | Array[1..*] of [IntakeFilterRule](intakefilterrule) |

**_Example:_**

```JSON
{
  "version": 8,
  "isActive": false,
  "skipForExistingStudents": true,
  "skipForStudyPermit": true,
  "skipForEnglishPlus": true,
  "skipForDeferral": false,
  "rules": [
    {
      "lastModifiedDate": "2020-01-14T13:40:58.5280933Z",
      "createdDate": "2020-01-14T08:40:58.5280933Z",
      "effectiveStatus": "Closed",
      "name": "Test Fall 2020",
      "isActive": true,
      "programRule": {
        "applicableTo": "Only",
        "items": [
          "program code"
        ]
      },
      "intakeRule": {
        "applicableTo": "AllExcept",
        "items": [
          "intake sis identifier"
        ]
      },
      "countryOfCitizenshipRule": {
        "applicableTo": "Only",
        "items": [
          "CN"
        ]
      },
      "agencyRule": {
        "applicableTo": "Only",
        "items": [
          "agency sis identifier"
        ]
      },
      "countryOfResidencyRule": {
        "applicableTo": "Only",
        "items": [
          "CA"
        ]
      },
    }
  ]
}

```

***

[Back to Event Data Model list](Data-Models)