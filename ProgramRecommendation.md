### `ProgramRecommendation` Data model ###

| Property               | Type                                                                                                           |
| ------------------     | -------------------------------------------------------------------------------------------------------------- |
| campusCode             | _string_ (min 1, max 4)  _[nullable]_ if intakeId or sisIdentifier is provided                                               |
| deliveryOption         | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption)) _[nullable]_ if intakeId or intakeSisIdentifier is provided   |
| programCode            | _string_ (min 1, max 10) _[nullable]_ if intakeId or sisIdentifier is provided                                               |
| startDate              | _string_ date string in format `yyyy-MM-dd` _[nullable]_ if intakeId or intakeSisIdentifier is provided                      |
| intakeId               | _[nullable] string_ guid if provided, then intakeSisIdentifier-campusCode-deliveryOption-programCode-startDate must be null  |
| intakeSisIdentifier    | _[nullable] string_ (min 1, max 100) if provided, then intakeId-campusCode-deliveryOption-programCode-startDate must be null |
| comments               | _string_ (min 1, max 2500)                                                                                                   |
| recommendationReason   | _string_ ([ProgramRecommendationReason Lookup](programrecommendationreason))                                                 |
| otherReasonDescription | _[nullable] string_ (min 1, max 100)                                                                                         |
| visible                | _boolean_                                                                                                                    |
| collegeSuggestion      | _boolean_                                                                                                                    |
| hasProgramAdmissionRequirements    | _boolean_                                                                                                        |
| hasProgramSupplementalRequirements | _boolean_                                                                                                        |
| trainingSite           | _[nullable] _string_ ([TrainingSite Lookup](trainingsite))                                                                   |

**_Example:_**

```JSON
{
  "campusCode" : "C4",
  "deliveryOption" : "fulltime",
  "programCode" : "TST1DG5",
  "startDate" : "2018-01-01",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeSisIdentifier" : "TDQ20391",
  "comments" : "comments",
  "recommendationReason": "other",
  "otherReasonDescription": "other reason",
  "visible": false,
  "collegeSuggestion": false,
  "hasProgramAdmissionRequirements": false,
  "hasProgramSupplementalRequirements": false,
  "trainingSite": null
}
```

***

[Back to Event Data Model list](Data-Models)