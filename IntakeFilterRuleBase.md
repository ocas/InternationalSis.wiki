### `IntakeFilterRuleBase` Data model ###

| Property                 | Type                                          |
| ------------------------ | --------------------------------------------- |
| effectiveStatus          | [Lookup](effectiveintakeavailabilitystatus)   |
| isActive                 | _boolean_                                     |
| name                     | _string_                                      |
| agencyRule               | _[nullable]_ [RuleBase](rulebase)             |
| campusRule               | _[nullable]_ [RuleBase](rulebase)             |
| countryOfResidencyRule   | _[nullable]_ [RuleBase](rulebase)             |
| countryOfCitizenshipRule | _[nullable]_ [RuleBase](rulebase)             |
| intakeRule               | _[nullable]_ [RuleBase](rulebase)             |
| programRule              | _[nullable]_ [RuleBase](rulebase)             |

## Rules are in 2 groups: ##

1. Who to apply it to (applicant's location and/or agency)
1. What catalog item(s) to apply it to (program, intake or campus)

### 1. Who the rule applies to ###

You must choose at least one, but up to all three rules below. If providing more than one, the rule will match `AND` between rules.

- agencyRule
- countryOfResidencyRule
- countryOfCitizenshipRule

### 2. What catalog items the rule applies to ###

You must choose one, and only one of the following below rules.

- intakeRule
- programRule
- campusRule

**_Validation of Items Array_**

The _items_ property for each rule will contain codes which refers to entities such as Country, Intake, Agency etc.  
Here's the full breakdown:
| Rule                     | Item Type                                          |
| ------------------------ | -------------------------------------------------- |
| agencyRule               | [Agency](agency) SIS Identifier                    |
| campusRule               | Campus Code (college provided during onboarding)   |
| countryOfResidencyRule   | [Country](country-and-provinces) ISO3166-1 alpha-2 |
| countryOfCitizenshipRule | [Country](country-and-provinces) ISO3166-1 alpha-2 |
| intakeRule               | [Intake](intake) Code                              |
| programRule              | [Program](program) Code                            |

**_Example 1:_**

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
    }
}
```

***

[Back to Event Data Model list](Data-Models)