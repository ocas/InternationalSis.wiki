### `UpdateOffer` Data model ###

| Property                | Type                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| applicationNumber       | _string_ (min 1, max 20)                                                                                                     |
| campusCode              | _string_ (min 1, max 4)  _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| deliveryOption          | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption)) _[nullable]_ if intakeId or intakeSisIdentifier is provided                       |
| programCode             | _string_ (min 1, max 10) _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| startDate               | _string_ date string in format `yyyy-MM-dd` _[nullable]_ if intakeId or intakeSisIdentifier is provided                      |
| intakeId                | _[nullable] string_ guid if provided, then intakeSisIdentifier-campusCode-deliveryOption-programCode-startDate must be null  |
| intakeSisIdentifier     | _[nullable] string_ (min 1, max 100) if provided, then intakeId-campusCode-deliveryOption-programCode-startDate must be null |
| studentId               | _[nullable] string_ (min 1, max 30)                                                                                          |
| isPreAdmit              | _boolean_                                                                                                                    |
| entryLevelType          | _[nullable] string_ ([EntryLevelType Lookup](entryleveltype))                                                                              |
| isExchange              | _[nullable] boolean_                                                                                                         |
| internshipType          | _[nullable] string_ ([InternshipType Lookup](internshiptype))                                                                              |
| internshipLength        | _[nullable] decimal(18,1)_ ([required] if internshipType == `optional` or `required` or `unpaidplacement`)                   |
| internshipDescription   | _[nullable] string_ (min 1, max 100)                                                                                         |
| instructionHours        | _[nullable] decimal(18,1)_                                                                                                   |
| expirationDate          | _[nullable] string_ date string in format `yyyy-MM-dd`                                                                       |
| intakeExpectedEndDate   | _[nullable] string_ date string in format `yyyy-MM-dd`                                                                       |
| firstPaymentAmount      | _[nullable] decimal(18,2)_                                                                                                   |
| firstPaymentDate        | _[nullable] string_ date string in format `yyyy-MM-dd`                                                                       |
| secondPaymentAmount     | _[nullable] decimal(18,2)_                                                                                                   |
| secondPaymentDate       | _[nullable] string_ date string in format `yyyy-MM-dd`                                                                       |
| tuitionFees             | _[nullable] decimal(18,2)_                                                                                                   |
| ancillaryFees           | _[nullable] decimal(18,2)_                                                                                                   |
| hasFinancialAid         | _boolean_                                                                                                                    |
| financialAidDescription | string_ (min 1, max 100) ([required] if hasFinancialAid == `true`)                                                           |
| conditions              | Array[0..5] of [OfferCondition](offercondition)                                                                             |
| customOfferLetter       | _[nullable]_ [NewBinaryDocumentInfo](newbinarydocumentinfo)                                                                 |
| futureIntake            | _[nullable]_ [Intake](intake) (Can not include an english Program.)                                                         |
| futureProgram           | _[nullable]_ [FutureProgram](futureprogram)                                                                                 |
| customField1            | _[nullable] string_ (min 0, max 255)                                                                                         |
| customField2            | _[nullable] string_ (min 0, max 255)                                                                                         |
| customField3            | _[nullable] string_ (min 0, max 255)                                                                                         |
| hidePreviousOfferLetter | _[nullable] boolean_                                                                                                         |

**_Example:_**

```JSON
{
  "applicationNumber" : "X1484934",
  "campusCode" : "C4",
  "deliveryOption" : "fulltime",
  "programCode" : "TST1DG5",
  "startDate" : "2018-01-01",
  "intakeId" : "00000000-0000-0000-0000-000000000000",
  "intakeSisIdentifier" : "TDQ20391",
  "isPreAdmit" : false,
  "isExchange" : true,
  "internshipType" : "notavailable",
  "instructionHours" : 5,
  "expirationDate" : "2018-01-01",
  "intakeExpectedEndDate" : "2018-12-01",
  "firstPaymentAmount" : 100,
  "firstPaymentDate" : "2018-01-01",
  "secondPaymentAmount": 200,
  "secondPaymentDate" : "2018-05-01",
  "tuitionFees" : 50,
  "ancillaryFees" : 50,
  "conditions": [],
  "customOfferLetter" : {},
  "futureIntake": {
    "campusCode" : "C4",
    "deliveryOption" : "fulltime",
    "programCode" : "TST1DG5",
    "startDate" : "2018-01-01",
    "intakeId" : "00000000-0000-0000-0000-000000000000",
    "intakeSisIdentifier" : "GEE28783"
  },
  "futureProgram": {},
  "customField1": "description 1",
  "customField2": "description 2",
  "customField3": "description 3",
  "hidePreviousOfferLetter": false
}
```

**_Notes:_**

Many of the fields on the [UpdateOffer](updateoffer) model can be left
undefined. The values will then be drawn from the already existing offer
within the OCAS International System.

_Note: Offer Conditions will always be reset each update. So if a previous
offer had condition A, B and C, and then you want to update only the offer
expiration date, you will need to provide condition A, B and C again. If
you don't provide conditions, it will mean they have been lifted (removed)
from the offer._

If a value is provided for `customOfferLetter` then that will be used,
otherwise the IAS will generate an offer letter on your behalf.

**Updates and Offer States**

It's important to know that the college can only update the offer when it's in certain states.

| States Allowed for Updates |
| - |
| Accepted |
| PreAdmitAccepted |
| PreAdmitted |
| PreRegistered |
| Paid |
| Sent |

| States Not Allowed for Updates |
| - |
| Revoked |
| Withdrawn |
| Declined |
| RefundRequested |
| DeferralRequested |

These states match the "state" property returned from the [OfferDetails](offerdetails)

***

[Back to Event Data Model list](Data-Models)