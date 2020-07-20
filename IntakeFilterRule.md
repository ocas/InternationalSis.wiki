### `IntakeFilterRule` Data model ###

| Property                 | Type                                          |
| ------------------------ | --------------------------------------------- |
| createdDate              | _string_ ISO 8601 Date Formatted String       |
| effectiveStatus          | _string_ [EffectiveIntakeAvailabilityStatus Lookup](effectiveintakeavailabilitystatus)   |
| isActive                 | _boolean_                                     |
| lastModifiedDate         | _string_ ISO 8601 Date Formatted String       |
| name                     | _string_                                      |
| agencyRule               | _[nullable]_ [RuleBase](rulebase)             |
| campusRule               | _[nullable]_ [RuleBase](rulebase)             |
| countryOfResidencyRule   | _[nullable]_ [RuleBase](rulebase)             |
| countryOfCitizenshipRule | _[nullable]_ [RuleBase](rulebase)             |
| intakeRule               | _[nullable]_ [RuleBase](rulebase)             |
| programRule              | _[nullable]_ [RuleBase](rulebase)             |

**_Example:_**

```JSON
{
    "createdDate": "2020-01-14T08:40:58.5280933Z",
    "effectiveStatus": "Closed",
    "isActive": true,
    "lastModifiedDate": "2020-01-14T13:40:58.5280933Z",
    "name": "Test Fall 2020",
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
    "countryOfCitizenshipRule": {
        "applicableTo": "Only",
        "items": [
            "CN"
        ]
    },
    "intakeRule": {
        "applicableTo": "AllExcept",
        "items": [
            "intake sis identifier"
        ]
    },
    "programRule": {
        "applicableTo": "Only",
        "items": [
            "program code"
        ]
    }
}
```

***

[Back to Event Data Model list](Data-Models)