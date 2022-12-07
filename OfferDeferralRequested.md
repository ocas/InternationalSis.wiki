### `OfferDeferralRequested` Data model ###

| Property             | Type                                                      |
| -------------------  | --------------------------------------------------------- |
| applicationNumber    | _string_ (min 1, max 20)                                  |
| campusCode           | _string_ (min 1, max 4)                                   |
| deliveryOption       | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))                 |
| programCode          | _string_ (min 1, max 10)                                  |
| startDate            | _string_ date string in format `yyyy-MM-dd`               |
| intakeId             | _string_ guid                                             |
| intakeSisIdentifier  | _[nullable] string_ (min 1, max 100)                      |
| studentId            | _[nullable] string_ (min 1, max 30)                       |
| timestamp            | _string_ ISO 8601 Date Formatted String                   |
| by                   | _string_ (min 1, max 255)                                 |
| createdDate          | _string_ ISO 8601 Date Formatted String                   |
| requestDescription   | _[nullable] string_ (min 1, max 100)                      |
| state                | _string_ (min 1, max 50) ([OfferDeferralState Lookup](offerdeferralstate))     |
| offerDeferalDocuments | Array[0..N] of [BinaryDocument](binarydocument)         |
| application          | _[nullable] [ApplicationFull](applicationFull)_           |
| majorDescription                | _[nullable] string_ ([ProgramMajor Lookup](programmajor))                                                 |
| masterType                      | _[nullable] string_ ([ProgramMasterType Lookup](programmastertype))                                       |
| teachingSubjectDescription      | _[nullable] string_ ([ProgramTeachingSubject Lookup](programteachingsubject))                             |
| teachingSubject2Description     | _[nullable] string_ ([programteachingsubject Lookup](programteachingsubject))                             |

**_Example:_**

```JSON
{
  "applicationNumber" : "X12345",
  "campusCode" : "main",
  "deliveryOption" : "fulltime",
  "programCode" : "TSTAD1",
  "startDate" : "2017-01-20",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeSisIdentifier" : "TDQ20391",
  "studentId" : "CNT100771",
  "timestamp" : "2017-12-08T17:19:02.3269001Z",
  "by" : "John Doe",
  "createdDate" : "2017-12-08T17:19:02.3269001Z",
  "requestDescription" : "Visa got rejected",
  "state" : "Request",
  "OfferDeferralDocuments" : [],
  "application": null,
  "majorDescription": null,
  "masterType": null,
  "teachingSubjectDescription": null,
  "teachingSubject2Description": null
}
```

***

[Back to Event Data Model list](Data-Models)