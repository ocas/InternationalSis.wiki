### `OfferRevoked` Data model ###

| Property            | Type                                        |
| ------------------- | ------------------------------------------- |
| applicationNumber   | _string_ (min 1, max 20)                    |
| campusCode          | _string_ (min 1, max 4)                     |
| deliveryOption      | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))  |
| programCode         | _string_ (min 1, max 10)                    |
| startDate           | _string_ date string in format `yyyy-MM-dd` |
| intakeId            | _string_ guid                               |
| intakeSisIdentifier | _[nullable] string_ (min 1, max 100)        |
| studentId           | _[nullable] string_ (min 1, max 30)                        |
| timestamp           | _string_ ISO 8601 Date Formatted String     |
| by                  | _string_ (min 1, max 255)                   |
| revokeType          | _string_ ([OfferRevokeType Lookup](offerrevoketype))       |
| otherReason         | _[nullable] string_ (min 1, max 100)        |
| majorDescription                | _[nullable] string_ ([ProgramMajor Lookup](programmajor))                                                 |
| masterType                      | _[nullable] string_ ([ProgramMasterType Lookup](programmastertype))                                       |
| teachingSubjectDescription      | _[nullable] string_ ([ProgramTeachingSubject Lookup](programteachingsubject))                             |
| teachingSubject2Description     | _[nullable] string_ ([ProgramTeachingSubject Lookup](programteachingsubject))                             |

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
  "timestamp" : "2017-12-08T17:19:02.3269001Z",
  "by" : "John Doe",
  "revokeType" : "other",
  "otherReason" : "something that isn't covered in the list of common responses",
  "majorDescription": null,
  "masterType": null,
  "teachingSubjectDescription": null,
  "teachingSubject2Description": null
}
```

***

[Back to Event Data Model list](Data-Models)