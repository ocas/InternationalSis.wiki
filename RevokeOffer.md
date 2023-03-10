### `RevokeOffer` Data model ###

| Property            | Type                                                                                                                         |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| applicationNumber   | _string_ (min 1, max 20)                                                                                                     |
| campusCode          | _string_ (min 1, max 4)  _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| deliveryOption      | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption)) _[nullable]_ if intakeId or intakeSisIdentifier is provided   |
| programCode         | _string_ (min 1, max 10) _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| startDate           | _string_ date string in format `yyyy-MM-dd` _[nullable]_ if intakeId or intakeSisIdentifier is provided                      |
| intakeId            | _[nullable] string_ guid if provided, then intakeSisIdentifier-campusCode-deliveryOption-programCode-startDate must be null  |
| intakeSisIdentifier | _[nullable] string_ (min 1, max 100) if provided, then intakeId-campusCode-deliveryOption-programCode-startDate must be null |
| revokeType          | _string_ ([OfferRevokeType Lookup](offerrevoketype))                                                                         |
| otherReason         | _[nullable] string_ (min 1, max 100)                                                                                         |
| sendNotification    | _boolean_ _[nullable]_ if provided, then it sends notification base in flag. Default is true.   		                         |

**_Example:_**

#### RevokeOffer JSON ####

```JSON
{
  "applicationNumber": "X1484937",
  "campusCode": "main",
  "deliveryOption": "fulltime",
  "programCode": "TSTA01",
  "startDate": "2018-08-17",
  "revokeType": "other",
  "otherReason" : "something that isn't covered in the list of common responses",
  "sendNotification" : true
}
```

#### RevokeOffer XML ####
_For Sender/Receiver Clients Only_

```XML
<root>
  <applicationNumber>X1484937</applicationNumber>
  <campusCode>main</campusCode>
  <deliveryOption>fulltime</deliveryOption>
  <programCode>TSTA01</programCode>
  <startDate>2018-08-17</startDate>
  <revokeType>other</revokeType>
  <otherReason>something that isn't covered in the list of common responses</otherReason>
</root>
```

***

[Back to Event Data Model list](Data-Models)