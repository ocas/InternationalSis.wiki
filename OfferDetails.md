### `OfferDetails` Data model ###

| Property                    | Type                                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| applicationNumber           | _string_ (min 1, max 20)                                                                                            |
| campusCode                  | _string_ (min 1, max 4)                                                                                             |
| deliveryOption              | _string_ ([IntakeDeliveryOption Lookup](intakedeliveryoption))                                                      |
| programCode                 | _string_ (min 1, max 10)                                                                                            |
| startDate                   | _string_ date string in format `yyyy-MM-dd`                                                                         |
| intakeId                    | _(guid) string_                                                                                                     |
| intakeSisIdentifier         | _[nullable] string_ (min 1, max 100), only populated if the value was provided when synchronizing intakes with IAS  |
| state                       | _string_ (min 1, max 50) ([OfferState Lookup](offerstate))                                                          |
| studentId                   | _[nullable] string_ (min 1, max 30)                                                                                 |
| entryLevelType              | _string_ ([EntryLevelType Lookup](entryleveltype))                                                                  |
| isExchange                  | _boolean_                                                                                                           |
| internshipType              | _string_ ([InternshipType Lookup](internshiptype))                                                                  |
| internshipLength            | _[nullable] decimal(18,1)_ ([required] if internshipType == `optional` or `required` or `unpaidplacement`)          |
| internshipDescription       | _[nullable] string_ (min 1, max 100)                                                                                |
| instructionHours            | _[nullable] decimal(18,1)_                                                                                          |
| expirationDate              | _string_ date string in format `yyyy-MM-dd`                                                                         |
| intakeExpectedEndDate       | _string_ date string in format `yyyy-MM-dd`                                                                         |
| firstPaymentAmount          | _decimal(18,2)_                                                                                                     |
| firstPaymentDate            | _string_ date string in format `yyyy-MM-dd`                                                                         |
| secondPaymentAmount         | _decimal(18,2)_                                                                                                     |
| secondPaymentDate           | _string_ date string in format `yyyy-MM-dd`                                                                         |
| tuitionFees                 | _decimal(18,2)_                                                                                                     |
| ancillaryFees               | _decimal(18,2)_                                                                                                     |
| hasFinancialAid             | _boolean_                                                                                                           |
| financialAidDescription     | _string_ (min 1, max 100) ([required] if hasFinancialAid == `true`)                                                 |
| conditions                  | Array[0..5] of [OfferCondition](offercondition)                                                                     |
| offerLetter                 | [BinaryDocument](binarydocument)                                                                                    |
| timestamp                   | _string_ ISO 8601 Date Formatted String                                                                             |
| by                          | _string_ (min 1, max 255)                                                                                           |
| futureIntake                | _[nullable]_ [FutureIntake](futureintake) (Can not include an english Program.)                                     |
| futureProgram               | _[nullable]_ [FutureProgram](futureprogram)                                                                         |
| paymentReceipts             | Array[0..N] of [BinaryDocument](binarydocument)                                                                     |
| proofOfPaymentDocuments     | Array[0..N] of [BinaryDocument](binarydocument)                                                                     |
| chargeTerms                 | _[nullable] string_ (min 0, max 20)                                                                                 |
| majorDescription            | _[nullable] string_ [ProgramMajor](programmajor)                                                                    |
| masterType                  | _[nullable] string_ [ProgramMasterType](programmastertype)                                                          |
| teachingSubjectDescription  | _[nullable] string_ [ProgramTeachingSubject](programteachingsubject)                                                |
| teachingSubject2Description | _[nullable] string_ [ProgramTeachingSubject](programteachingsubject)                                                |
| trainingSite                | _[nullable] _string_ ([TrainingSite Lookup](trainingsite))                                                          |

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
  "proofOfPaymentDocuments": [],
  "chargeTerms": "2",
  "majorDescription": null,
  "masterType": null,
  "teachingSubjectDescription": null,
  "teachingSubject2Description": null,
  "trainingSite": null
}
```

#### XML Example: ####
_For Sender/Receiver Clients Only_

```XML
<root>
  <applicationNumber>X1484934</applicationNumber>
  <campusCode>C4</campusCode>
  <deliveryOption>fulltime</deliveryOption>
  <programCode>TST1DG5</programCode>
  <intakeId />
  <intakeSisIdentifier />
  <state>Sent</state>
  <startDate>2018-06-25</startDate>
  <isExchange>true</isExchange>
  <internshipType>notavailable</internshipType>
  <instructionHours>5</instructionHours>
  <expirationDate>2018-01-01</expirationDate>
  <intakeExpectedEndDate>2018-12-01</intakeExpectedEndDate>
  <firstPaymentAmount>100</firstPaymentAmount>
  <firstPaymentDate>2018-01-01</firstPaymentDate>
  <secondPaymentAmount>200</secondPaymentAmount>
  <secondPaymentDate>2018-05-01</secondPaymentDate>
  <tuitionFees>50</tuitionFees>
  <ancillaryFees>50</ancillaryFees>
  <hasFinancialAid>true</hasFinancialAid>
  <financialAidDescription>Acme Scholarship</financialAidDescription>
  <conditions>
    <item>
      <offerConditionType>eslcomplete</offerConditionType>
    </item>
    <item>
      <offerConditionType>other</offerConditionType>
      <other>Must get straight A's</other>
    </item>
  </conditions>
  <offerLetter>
    <id>00000000-0000-0000-0000-000000000000</id>
    <link>https://somelinktodocument</link>
    <name>myofferletter.pdf</name>
    <mimeType>application/pdf</mimeType>
    <uploaded>2018-12-08T16:22:01Z</uploaded>
    <uploadedBy>Beth Smith</uploadedBy>
  </offerLetter>
  <timestamp>2018-03-07T16:22:02Z</timestamp>
  <by>Beth MacDonald</by>
  <futureIntake>
    <campusCode>C4</campusCode>
    <deliveryOption>fulltime</deliveryOption>
    <programCode>TST1DG5</programCode>
    <startDate>2019-06-25</startDate>
  </futureIntake>
  <futureProgram></futureProgram>
  <paymentReceipts></paymentReceipts>
  <proofOfPaymentDocuments></proofOfPaymentDocuments>
  <chargeTerms>2</chargeTerms>
  <majorDescription></majorDescription>
  <masterType></masterType>
  <teachingSubjectDescription></teachingSubjectDescription>
  <teachingSubject2Description></teachingSubject2Description>
</root>
```

***

[Back to Event Data Model list](Data-Models)
