### `IntakeFull` Data model ###

| Property             | Type                                                  |
| -------------------- | ----------------------------------------------------- |
| campusCode           | _string_ (min 1, max 4)                               |
| deliveryOption       | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))             |
| programCode          | _string_ (min 1, max 10)                              |
| startDate            | _string_ date string in format `yyyy-MM-dd`           |
| code                 | _[nullable] string_ (min 1, max 100)  (Note: code is the same as intakesisIdentifier)            |
| intakeLengthType     | _string_ ([IntakeLengthType Lookup](intakelengthtype))                 |
| intakeLength         | _decimal(18,1)_  (Greater than 0                                     |
| availabilityStatus   | _string_ ([IntakeAvailabilityStatus Lookup](intakeavailabilitystatus))         |
| enrollmentMaximum    | _number_ (Greater or equal than 0)                                         |
| intakeEntryLevels    | Array[1..*] of _string_ ([IntakeEntryLevels Lookup](intakeentrylevels)) |
| expectedEndDate      | _string_ date string in format `yyyy-MM-dd`           |
| offerExpirationDate  | _string_ date string in format `yyyy-MM-dd`           |
| internshipLength     | _[nullable] decimal(18,1)_                            |
| instructionHours     | _[nullable] decimal(18,1)_                            |
| workTerms            | _[nullable] number_                                   |
| firstPaymentAmount   | _[nullable] decimal(18,2)_                            |
| firstPaymentDate     | _string_ date string in format `yyyy-MM-dd`           |
| secondPaymentAmount  | _[nullable] decimal(18,2)_                            |
| secondPaymentDate    | _string_ date string in format `yyyy-MM-dd`           |
| thirdPaymentAmount   | _[nullable] decimal(18,2)_                            |
| thirdPaymentDate     | _string_ date string in format `yyyy-MM-dd`           |
| fourthPaymentAmount  | _[nullable] decimal(18,2)_                            |
| fourthPaymentDate    | _string_ date string in format `yyyy-MM-dd`           |
| fifthPaymentAmount   | _[nullable] decimal(18,2)_                            |
| fifthPaymentDate     | _string_ date string in format `yyyy-MM-dd`           |
| sixthPaymentAmount   | _[nullable] decimal(18,2)_                            |
| sixthPaymentDate     | _string_ date string in format `yyyy-MM-dd`           |
| firstDepositAmount   | _[nullable] decimal(18,2)_                            |
| firstDepositDate     | _string_ date string in format `yyyy-MM-dd`           |
| secondDepositAmount  | _[nullable] decimal(18,2)_                            |
| secondDepositDate    | _string_ date string in format `yyyy-MM-dd`           |
| thirdDepositAmount   | _[nullable] decimal(18,2)_                            |
| thirdDepositDate     | _string_ date string in format `yyyy-MM-dd`           |
| fourthDepositAmount  | _[nullable] decimal(18,2)_                            |
| fourthDepositDate    | _string_ date string in format `yyyy-MM-dd`           |
| fifthDepositAmount   | _[nullable] decimal(18,2)_                            |
| fifthDepositDate     | _string_ date string in format `yyyy-MM-dd`           |
| sixthDepositAmount   | _[nullable] decimal(18,2)_                            |
| sixthDepositDate     | _string_ date string in format `yyyy-MM-dd`           |
| tuitionFees          | _[nullable] decimal(18,2)_                            |
| ancillaryFees        | _[nullable] decimal(18,2)_                            |
| additionalFeesOne    | _[nullable] decimal(18,2)_                            |
| additionalFeesTwo    | _[nullable] decimal(18,2)_                            |
| additionalFeesThree  | _[nullable] decimal(18,2)_                            |
| additionalFeesFour   | _[nullable] decimal(18,2)_                            |
| additionalFeesFive   | _[nullable] decimal(18,2)_                            |
| approximateProgramLength | _[nullable] decimal(18,2)_                        |
| arrivalDate          | _string_ date string in format `yyyy-MM-dd`           |
| lastRegisterDate     | _string_ date string in format `yyyy-MM-dd`           |
| hidden               | _boolean_                                             |
| deliveryType         | _[nullable] string_ ([IntakeDeliveryType Lookup](intakedeliverytype)) |
| fiftyPctCutOffDate   | _[nullable] string_ date string in format `yyyy-MM-dd`           |
| additionalNotes      | _[nullable] string_ (max 1000)                                   |


**_Example:_**

```JSON
{
  "campusCode": "MAIN",
  "deliveryOption": "fulltime",
  "programCode": "H2TR",
  "code": "NU65Z6M36",
  "startDate": "2020-01-19",
  "intakeLengthType": "semesters",
  "intakeLength": 1,
  "availabilityStatus": "Open",
  "enrollmentMaximum": 0,
  "intakeEntryLevels": [
    "08"
  ],
  "expectedEndDate": null,
  "offerExpirationDate": "2020-06-19",
  "internshipLength": null,
  "instructionHours": null,
  "workTerms": null,
  "firstPaymentAmount": 1494,
  "firstPaymentDate": "2020-02-19",
  "secondPaymentAmount": 971,
  "secondPaymentDate": "2020-03-19",
  "thirdPaymentAmount": 1414,
  "thirdPaymentDate": "2020-04-19",
  "fourthPaymentAmount": 1179,
  "fourthPaymentDate": "2020-05-19",
  "fifthPaymentAmount": 1179,
  "fifthPaymentDate": "2020-05-19",
  "sixthPaymentAmount": 1179,
  "sixthPaymentDate": "2020-05-19",
  "firstDepositAmount": null,
  "firstDepositDate": null,
  "secondDepositAmount": null,
  "secondDepositDate": null,
  "thirdDepositAmount": null,
  "thirdDepositDate": null,
  "fourthDepositAmount": null,
  "fourthDepositDate": null,
  "fifthDepositAmount": null,
  "fifthDepositDate": null,
  "sixthDepositAmount": null,
  "sixthDepositDate": null,
  "tuitionFees": null,
  "ancillaryFees": null,
  "additionalFeesOne": null,
  "additionalFeesTwo": null,
  "additionalFeesThree": null,
  "additionalFeesFour": null,
  "additionalFeesFive": null,
  "approximateProgramLength": null,
  "arrivalDate": null,
  "lastRegisterDate": null,
  "hidden": false,
  "deliveryType": "online",
  "fiftyPctCutOffDate": "2021-01-01",
  "additionalNotes": "some notes"
}
```

***

[Back to Event Data Model list](Data-Models)
