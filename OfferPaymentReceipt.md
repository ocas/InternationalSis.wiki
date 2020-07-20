### `OfferPaymentReceipt` Data model ###

| Property                | Type                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| applicationNumber       | _string_ (min 1, max 20)                                                                                                     |
| campusCode              | _string_ (min 1, max 4)  _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| deliveryOption          | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption)) _[nullable]_ if intakeId or intakeSisIdentifier is provided                       |
| programCode             | _string_ (min 1, max 10) _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| startDate               | _string_ date string in format `yyyy-MM-dd` _[nullable]_ if intakeId or intakeSisIdentifier is provided                      |
| intakeId                | _[nullable] string_ guid if provided, then intakeSisIdentifier-campusCode-deliveryOption-programCode-startDate must be null  |
| intakeSisIdentifier     | _[nullable] string_ (min 1, max 100) if provided, then intakeId-campusCode-deliveryOption-programCode-startDate must be null |
| receipt                 | _[nullable]_ [NewBinaryDocumentInfo](newbinarydocumentinfo) cannot provide both 'receipt' and 'generateReceiptInfo'         |
| generateReceiptInfo     | _[nullable]_ [NewPaymentReceiptInfo](newpaymentreceiptinfo)                                                                 |
| sendReceiptNotification | _[nullable] boolean_ will send an e-mail notification to the applicant/agent indicating receipt is attached to offer         |

**_Notes:_**

For 'sendReceiptNotification', null and false are treated the same. Only a true
value will send the e-mail notification.

When using this object for the **AddOfferPaymentReceipt** event, the offer must
be in the Paid or PreRegistered state. Unlike PayOffer, this will not transition
the offer state, and can be called repeatedly (no limit). You must provide one of
'receipt' or 'generateReceiptInfo' with this event (but not both).

When using this object for the **PayOffer** event, the offer must be in the Sent
or Accepted state. This event can only be called once, because it transitions the
offer state into Paid.

**_Example:_**

#### OfferPaymentReceipt JSON ####

```JSON
{
  "applicationNumber": "X1484937",
  "campusCode": "main",
  "deliveryOption": "fulltime",
  "programCode": "TSTA01",
  "startDate": "2018-11-14",
  "receipt": {
    "data": "[base 64 encoded string]",
    "name": "filename.jpg",
    "mimeType": "image/jpeg",
    "length": 96041
  },
  "generateReceiptInfo": null,
  "sendReceiptNotification": true
}
```

#### OfferPaymentReceipt XML ####
_For Sender/Receiver Clients Only_

```XML
<root>
  <applicationNumber>X1484937</applicationNumber>
  <campusCode>main</campusCode>
  <deliveryOption>fulltime</deliveryOption>
  <programCode>TSTA01</programCode>
  <startDate>2018-11-14</startDate>
  <receipt>
    <data>[base 64 encoded string]</data>
    <name>filename.jpg</name>
    <mimeType>image/jpeg</mimeType>
    <length>96041</length>
  </receipt>
  <sendReceiptNotification>true</sendReceiptNotification>
</root>
```

***

[Back to Event Data Model list](Data-Models)