### `Intake` Data model ###

| Property            | Type                                        |
| --------------------| ------------------------------------------- |
| campusCode          | _string_ (min 1, max 4)                     |
| deliveryOption      | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))   |
| programCode         | _string_ (min 1, max 10)                    |
| startDate           | _string_ date string in format `yyyy-MM-dd` |
| intakeId            | _[nullable] string_ guid                    |
| intakesisIdentifier | _[nullable] string_ (min 1, max 100)        |

**_Example:_**

```JSON
{
  "campusCode" : "C4",
  "deliveryOption" : "fulltime",
  "programCode" : "TST1DG5",
  "startDate" : "2018-01-01",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeSisIdentifier" : "TDQ20391"
}
```

***

[Back to Event Data Model list](Data-Models)