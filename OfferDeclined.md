### `OfferDeclined` Data model ###

| Property            | Type                                        |
| ------------------- | ------------------------------------------- |
| applicationNumber   | _string_ (min 1, max 20)                    |
| campusCode          | _string_ (min 1, max 4)                     |
| deliveryOption      | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))  |
| programCode         | _string_ (min 1, max 10)                    |
| startDate           | _string_ date string in format `yyyy-MM-dd` |
| intakeId            | _string_ guid                               |
| intakeSisIdentifier | _[nullable] string_ (min 1, max 100)        |
| studentId           | _[nullable] string_ (min 1, max 30)         |
| timestamp           | _string_ ISO 8601 Date Formatted String     |
| by                  | _string_ (min 1, max 255)                   |
| DeclineReasonType   | _[nullable] string_ ([OfferDeclineReasons Lookup](offerdeclinereasons)) |
| DeclineOtherReason  | _[nullable] string_ (min 0, max 255)   |
| DeclineOtherCanadianInstitution | _[nullable] string_ (min 0, max 255)                                                                      |
| DeclineOtherCountryInstitution  | _[nullable] string_ ISO3166-1 alpha-2 [see Country and Provinces Lookup](country-and-provinces)           |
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
  "declineReasonType" : "financial-problem",
  "declineOtherReason" : null,
  "declineOtherCanadianInstitution" : null,
  "declineOtherCountryInstitution" : null,
  "majorDescription": null,
  "masterType": null,
  "teachingSubjectDescription": null,
  "teachingSubject2Description": null
}
```

***

[Back to Event Data Model list](Data-Models)