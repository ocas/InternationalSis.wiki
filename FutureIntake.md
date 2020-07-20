### `FutureIntake` Data model ###

| Property             | Type                                                                |
| -------------------- | ------------------------------------------------------------------- |
| campusCode           | _string_ (min 1, max 4)                                             |
| deliveryOption       | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))                           |
| programCode          | _string_ (min 1, max 10)                                            |
| startDate            | _string_ date string in format `yyyy-MM-dd`                         |
| intakeId             | _[nullable] string_ guid                                            |
| intakesisIdentifier  | _[nullable] string_ (min 1, max 100)                                |
| expectedEndDate      | _string_ date string in format `yyyy-MM-dd` _[nullable]_            |
| firstPaymentAmount   | _[nullable] decimal(18,1)_                                          |
| firstPaymentDate     | _string_ date string in format `yyyy-MM-dd` _[nullable]_            |
| tuitionFee           | _[nullable] decimal(18,1)_                                          |
| internshipType       | _string_ (min 1, max 50) ([InternshipType Lookup](internshiptype)) _[nullable]_    |
| internshipDescription| _string_ (min 1, max 100) _[nullable]_                              |
| internshipLength     | _[nullable] decimal(18,1)_                                          |
| conditions           | Array[0..5] of [OfferCondition](offercondition)                     |

**_Example:_**

```JSON
{
  "campusCode" : "C4",
  "deliveryOption" : "fulltime",
  "programCode" : "TST1DG5",
  "startDate" : "2018-01-01",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeSisIdentifier" : "TDQ20391",
  "expectedEndDate": "2018-05-01",
  "firstPaymentAmount": "50",
  "firstPaymentDate": "2019-02-01",
  "tuitionFee": "50",
  "internshipType": "notavailable",
  "internshipDescription": "",
  "internshipLength": "5",
  "conditions": [],
}
```

***

[Back to Event Data Model list](Data-Models)