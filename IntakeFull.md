### `IntakeFull` Data model ###

| Property             | Type                                                  | Description                 |
| -------------------- | ----------------------------------------------------- | ----------------------------|
| campusCode           | _string_ (min 1, max 4)                               | Campus  |
| deliveryOption       | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))             | Delivery Option  |
| programCode          | _string_ (min 1, max 10)                              | Parent program (by code)  |
| startDate            | _string_ date string in format `yyyy-MM-dd`           | Start Date |
| intakeId             | _[nullable] string_ guid                              | Intake Id  |
| intakeSisIdentifier  | _[nullable] string_ (min 1, max 100)  (Note: code is the same as intakeSisIdentifier)            | SIS Identifier |
| intakeLengthType     | _string_ ([IntakeLengthType Lookup](intakelengthtype))                 | Intake length units of measure |
| intakeLength         | _decimal(18,1)_  (Greater than 0                                     | Intake length |
| availabilityStatus   | _string_ ([IntakeAvailabilityStatus Lookup](intakeavailabilitystatus))         | Availability |
| enrollmentMaximum    | _number_ (Greater or equal than 0)                                         | Number of International Seats allotted for the intake |
| intakeEntryLevels    | Array[1..*] of _string_ ([IntakeEntryLevels Lookup](intakeentrylevels)) | Entry Level |
| expectedEndDate      | _[nullable] string_ date string in format `yyyy-MM-dd`           | Expected End Date |
| offerExpirationDate  | _[nullable] string_ date string in format `yyyy-MM-dd`           | Expiry Data for an Offer |
| internshipLength     | _[nullable] decimal(18,1)_                            | Length of Internship (required if Program Internship type is one of required, optional, unpaidplacement, requiredinternship, industryplacement or fieldplacement) |
| instructionHours     | _[nullable] decimal(18,1)_                            | Length of Instruction (hours / week) |
| workTerms            | _[nullable] number_                                   | Number of Work Terms |
| firstPaymentAmount   | _[nullable] decimal(18,2)_                            | Fees - First payment amount |
| firstPaymentDate     | _string_ date string in format `yyyy-MM-dd`           | Fees - First payment due date |
| secondPaymentAmount  | _[nullable] decimal(18,2)_                            | Fees - Second payment amount |
| secondPaymentDate    | _string_ date string in format `yyyy-MM-dd`           | Fees - Second payment due date |
| thirdPaymentAmount   | _[nullable] decimal(18,2)_                            | Fees - Third payment amount |
| thirdPaymentDate     | _string_ date string in format `yyyy-MM-dd`           | Fees - Third payment due date |
| fourthPaymentAmount  | _[nullable] decimal(18,2)_                            | Fees - Fourth payment amount |
| fourthPaymentDate    | _string_ date string in format `yyyy-MM-dd`           | Fees - Fourth payment due date |
| fifthPaymentAmount   | _[nullable] decimal(18,2)_                            | Fees - Fifth payment amount |
| fifthPaymentDate     | _string_ date string in format `yyyy-MM-dd`           | Fees - Fifth payment due date |
| sixthPaymentAmount   | _[nullable] decimal(18,2)_                            | Fees - Sixth payment amount |
| sixthPaymentDate     | _string_ date string in format `yyyy-MM-dd`           | Fees - Sixth payment due date |
| firstDepositAmount   | _[nullable] decimal(18,2)_                            | Deposit - First deposit amount |
| firstDepositDate     | _string_ date string in format `yyyy-MM-dd`           | Deposit - First deposit due date |
| secondDepositAmount  | _[nullable] decimal(18,2)_                            | Deposit - Second deposit amount |
| secondDepositDate    | _string_ date string in format `yyyy-MM-dd`           | Deposit - Second deposit due date |
| thirdDepositAmount   | _[nullable] decimal(18,2)_                            | Deposit - Third deposit amount |
| thirdDepositDate     | _string_ date string in format `yyyy-MM-dd`           | Deposit - Third deposit due date |
| fourthDepositAmount  | _[nullable] decimal(18,2)_                            | Deposit - Fourth deposit amount |
| fourthDepositDate    | _string_ date string in format `yyyy-MM-dd`           | Deposit - Fourth deposit due date |
| fifthDepositAmount   | _[nullable] decimal(18,2)_                            | Deposit - Fifth deposit amount |
| fifthDepositDate     | _string_ date string in format `yyyy-MM-dd`           | Deposit - Fifth deposit due date |
| sixthDepositAmount   | _[nullable] decimal(18,2)_                            | Deposit - Sixth deposit amount |
| sixthDepositDate     | _string_ date string in format `yyyy-MM-dd`           | Deposit - Sixth deposit due date |
| tuitionFees          | _[nullable] decimal(18,2)_                            | Tuition Fees |
| ancillaryFees        | _[nullable] decimal(18,2)_                            | Ancillary Fees |
| additionalFeesOne    | _[nullable] decimal(18,2)_                            | Additional Fees One |
| additionalFeesTwo    | _[nullable] decimal(18,2)_                            | Additional Fees Two |
| additionalFeesThree  | _[nullable] decimal(18,2)_                            | Additional Fees Three |
| additionalFeesFour   | _[nullable] decimal(18,2)_                            | Additional Fees Four |
| additionalFeesFive   | _[nullable] decimal(18,2)_                            | Additional Fees Five |
| approximateProgramLength | _[nullable] decimal(18,2)_                        | Approx. Length (Years) |
| arrivalDate          | _string_ date string in format `yyyy-MM-dd`           | Arrival/Orientation Date |
| lastRegisterDate     | _string_ date string in format `yyyy-MM-dd`           | Last Day to Register |
| hidden               | _boolean_                                             | Hide the intake |
| deliveryType         | _[nullable] string_ ([IntakeDeliveryType Lookup](intakedeliverytype)) | Delivery Type |
| fiftyPctCutOffDate   | _[nullable] string_ date string in format `yyyy-MM-dd`           | 50% Cut off date |
| additionalNotes      | _[nullable] string_ (max 1000)                                   | Additional Notes |
| chargeTerms          | _[nullable] string_ (max 20)                                     | Charge Terms     |
| assessmentTestCodes  | Array[0..*] of _AssessmentTestCode_ ([AssessmentTestCode](assessmenttestcode)) | Assessment Test Codes |

**_Note_**

- An intake cannot be deleted when there is at least one application tied to that intake.
- The following fields cannot be modified after the Intake is created: Program, Campus Name, Length, Length Units of Measure, Application Cycle, Term, Start Date, Availability, Delivery, SIS Intake Identifier. Please contact OCAS for more details.

**_Example:_**

```JSON
{
  "campusCode": "MAIN",
  "deliveryOption": "fulltime",
  "programCode": "H2TR",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeSisIdentifier": "NU65Z6M36",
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
  "additionalNotes": "some notes",
  "chargeTerms": "1",
  "assessmentTestCodes": []
}
```

***

[Back to Event Data Model list](Data-Models)
