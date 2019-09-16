| Property                | Type                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| applicationNumber       | _string_ (min 1, max 20)                                                                                                     |
| campusCode              | _string_ (min 1, max 4)  _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| deliveryOption          | _string_ ([Lookup](intakedeliveryoption)) _[nullable]_ if intakeId or intakeSisIdentifier is provided                       |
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

```JSON
{
  "applicationNumber" : "X12345",
  "campusCode" : "main",
  "deliveryOption" : "fulltime",
  "programCode" : "TSTAD1",
  "startDate" : "2018-01-20",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeSisIdentifier" : "TDQ20391",
  "receipt" : null
}
```

XML Example: See [Appendix: OfferPaymentReceipt](examples#offerpaymentreceipt)