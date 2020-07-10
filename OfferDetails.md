### `OfferDetails` Data model ###

| Property                | Type                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| applicationNumber       | _string_ (min 1, max 20)                                                                                                     |
| campusCode              | _string_ (min 1, max 4)  _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| deliveryOption          | _string_ ([Lookup](intakedeliveryoption)) _[nullable]_ if intakeId or intakeSisIdentifier is provided                        |
| programCode             | _string_ (min 1, max 10) _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| startDate               | _string_ date string in format `yyyy-MM-dd` _[nullable]_ if intakeId or intakeSisIdentifier is provided                      |
| intakeId                | _[nullable] string_ guid if provided, then intakeSisIdentifier-campusCode-deliveryOption-programCode-startDate must be null  |
| intakeSisIdentifier     | _[nullable] string_ (min 1, max 100) if provided, then intakeId-campusCode-deliveryOption-programCode-startDate must be null |
| state                   | _string_ (min 1, max 50) ([Lookup](offerstate))                                                                              |
| studentId               | _[nullable] string_ (min 1, max 30)                                                                                          |
| entryLevelType          | _string_ ([Lookup](entryleveltype))                                                                                          |
| isExchange              | _boolean_                                                                                                                    |
| internshipType          | _string_ ([Lookup](internshiptype))                                                                                          |
| internshipLength        | _[nullable] decimal(18,1)_ ([required] if internshipType == `optional` or `required` or `unpaidplacement`)                   |
| internshipDescription   | _[nullable] string_ (min 1, max 100)                                                                                         |
| instructionHours        | _[nullable] decimal(18,1)_                                                                                                   |
| expirationDate          | _string_ date string in format `yyyy-MM-dd`                                                                                  |
| intakeExpectedEndDate   | _string_ date string in format `yyyy-MM-dd`                                                                                  |
| firstPaymentAmount      | _decimal(18,2)_                                                                                                              |
| firstPaymentDate        | _string_ date string in format `yyyy-MM-dd`                                                                                  |
| secondPaymentAmount     | _decimal(18,2)_                                                                                                              |
| secondPaymentDate       | _string_ date string in format `yyyy-MM-dd`                                                                                  |
| tuitionFees             | _decimal(18,2)_                                                                                                              |
| ancillaryFees           | _decimal(18,2)_                                                                                                              |
| hasFinancialAid         | _boolean_                                                                                                                    |
| financialAidDescription | _string_ (min 1, max 100) ([required] if hasFinancialAid == `true`)                                                          |
| conditions              | Array[0..5] of [OfferCondition](offercondition)                                                                              |
| offerLetter             | [BinaryDocument](binarydocument)                                                                                             |
| timestamp               | _string_ ISO 8601 Date Formatted String                                                                                      |
| by                      | _string_ (min 1, max 255)                                                                                                    |
| futureIntake            | _[nullable]_ [FutureIntake](futureintake) (Can not include an english Program.)                                              |
| futureProgram           | _[nullable]_ [FutureProgram](futureprogram)                                                                                  |
| paymentReceipts         | Array[0..N] of ([BinaryDocument](binarydocument))                                                                            |
| proofOfPaymentDocuments | Array[0..N] of ([BinaryDocument](binarydocument))                                                                            |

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
  "state" : "Sent",
  "isExchange" : true,
  "internshipType" : "notavailable",
  "expirationDate" : "2018-01-01",
  "intakeExpectedEndDate" : "2018-12-01",
  "firstPaymentAmount" : 100,
  "firstPaymentDate" : "2018-01-01",
  "secondPaymentAmount": 200,
  "secondPaymentDate" : "2018-05-01",
  "tuitionFees" : 50,
  "ancillaryFees" : 50,
  "hasFinancialAid": true,
  "financialAidDescription": "Acme Scholarship",
  "conditions": [],
  "offerLetter" : {
    "id": "00000000-0000-0000-0000-000000000000",
    "link": "https://someurltodownloadfile",
    "name": "filename.jpg",
    "mimeType": "image/jpeg",
    "uploaded": "2017-12-08T17:19:02.3269001Z",
    "uploadedBy": "Jane Smith"
  },
  "timestamp" : "2017-12-08T17:19:02.3269001Z",
  "by" : "John Doe",
  "futureIntake": {
    "campusCode" : "C4",
    "deliveryOption" : "fulltime",
    "programCode" : "TST1DG5",
    "startDate" : "2018-01-01",
    "intakeId" : "00000000-0000-0000-0000-000000000000",
    "intakeSisIdentifier" : "EWE34823",
  },
  "futureProgram": {},
  "paymentReceipts": [],
  "proofOfPaymentDocuments": []
}
```

XML Example: See [Appendix: OfferCreated](examples#offercreated)

***

[Back to Event Data Model list](Data-Models)
