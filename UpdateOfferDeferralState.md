### `UpdateOfferDeferralState` Data model ###

| Property             | Type                                                                     |
| -------------------  | ------------------------------------------------------------------------ |
| applicationNumber    | _string_ (min 1, max 20)                                                 |
| campusCode           | _string_ (min 1, max 4)                                                  |
| deliveryOption       | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))           |
| programCode          | _string_ (min 1, max 10)                                                 |
| startDate            | _string_ date string in format `yyyy-MM-dd`                              |
| intakeId             | _string_ guid                                                            |
| intakeSisIdentifier  | _[nullable] string_ (min 1, max 100)                                     |
| state                | _string_ (min 1, max 50) ([OfferDeferralState Lookup](offerdeferralstate))   |
| comments             | _[nullable] string_ (min 1, max 255)                                     |
| sendNotification     | _boolean_ Send an email to the applicant/agent                           |

**_Example:_**

```JSON
{
  "applicationNumber" : "X12345",
  "campusCode" : "main",
  "deliveryOption" : "fulltime",
  "programCode" : "TSTAD1",
  "startDate" : "2017-01-20",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "state" : "InProgress",
  "comments": "",
  "sendNotification": true
}
```

***

[Back to Event Data Model list](Data-Models)