| Property                 | Type                                          |
| ------------------------ | --------------------------------------------- |
| effectiveStatus          | [Lookup](effectiveintakeavailabilitystatus)   |
| isActive                 | _boolean_                                     |
| name                     | _string_                                      |
| agencyRule               | _[nullable]_ [RuleBase](rulebase)             |
| countryOfResidencyRule   | _[nullable]_ [RuleBase](rulebase)             |
| countryOfCitizenshipRule | _[nullable]_ [RuleBase](rulebase)             |
| intakeRule               | _[nullable]_ [RuleBase](rulebase)             |
| programRule              | _[nullable]_ [RuleBase](rulebase)             |

**_Note_**

At least one of the following rules must be provided:
- agencyRule
- countryOfResidencyRule
- countryOfCitizenshipRule

Also, at least one of the following rules must be provided:
- intakeRule
- programRule

**_Validation of Items Array_**

The _items_ property for each rule will contain codes which refers to entities such as Country, Intake, Agency etc.  
Here's the full breakdown:
| Rule                     | Item Type                                          |
| ------------------------ | -------------------------------------------------- |
| agencyRule               | [Agency](agency) SIS Identifier                    |
| countryOfResidencyRule   | [Country](country-and-provinces) ISO3166-1 alpha-2 |
| countryOfCitizenshipRule | [Country](country-and-provinces) ISO3166-1 alpha-2 |
| intakeRule               | [Intake](intake) Code                              |
| programRule              | [Program](program) Code                            |

**_Example:_**

```JSON
{
    "effectiveStatus": "Closed",
    "isActive": true,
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
    },
}
```