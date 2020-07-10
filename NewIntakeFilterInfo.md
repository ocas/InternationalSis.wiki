### `NewIntakeFilterInfo` Data model ###

| Property                | Type                                                        |
| ----------------------- | ----------------------------------------------------------- |
| isActive                | _boolean_                                                   |
| skipForExistingStudents | _boolean_                                                   |
| skipForStudyPermit      | _boolean_                                                   |
| skipForEnglishPlus      | _boolean_                                                   |
| rules                   | Array[1..*] of [IntakeFilterRuleBase](intakefilterrulebase) |

**_Example:_**

```JSON
{
  "isActive": false,
  "skipForExistingStudents": true,
  "skipForStudyPermit": true,
  "skipForEnglishPlus": true,
  "rules": [
    {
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