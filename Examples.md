### ApplicationFull ###

Used by:
- SisInboundEventType.ApplicationSubmitted
- SisInboundEventType.ApplicationScreened
- SisInboundEventType.ApplicationClosed

The ApplicationFull object includes a variety of Applicant and Application data.
Note: Empty JSON collections are not represented within the XML.

#### ApplicationFull Submitted JSON ####

```JSON
{
  "id": "85aee8dc-3bdc-e711-8737-e4b318b38df4",
  "number": "X1485152",
  "agency": {
    "name": "Agency Test",
    "sisIdentifier": "ABC123",
    "id": "083d06b1-4224-4003-919a-fd9fedff428a"
  },
  "applicant": {
    "id": "7036e524-305c-4fb6-b45c-61a9f828f35c",
    "number": "X1185682",
    "version": 2,
    "created": "2017-12-08T17:19:02.3269001Z",
    "legalName": {
      "firstName": "Esperanza",
      "middleNames": [
        "Jon",
        "Al"
      ],
      "lastName": "Medhurst",
      "prefix": null,
      "suffix": null
    },
    "dateOfBirth": "1908-03-02",
    "canadianStatus": "none",
    "primaryCitizenshipCountry": "ET",
    "countryOfBirth": "ET",
    "primaryLanguage": "EN",
    "passportNumber": "AB1234567",
    "fullLegalName": "Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst",
    "casualNames": [
      {
        "firstName": "Lexus",
        "middleNames": [],
        "lastName": "Abe",
        "prefix": null,
        "suffix": null
      }
    ],
    "gender": "female",
    "mailingAddress": {
      "street": "083 Ismael Lock",
      "apartment": "4579",
      "city": "Sybletown",
      "province": null,
      "country": "BS",
      "postalCode": "16178"
    },
    "currentAddress": {
      "street": "35775 Jessica Street",
      "apartment": "59129",
      "city": "South Sandrine",
      "province": null,
      "country": "TW",
      "postalCode": "97474"
    },
    "phones": [
      {
        "type": "home",
        "number": "US+19083680301",
        "ext": null
      },
      {
        "type": "mobile",
        "number": "US+15259228253",
        "ext": null
      }
    ],
    "emails": [
      "Esperanza77@mailinator.com",
      "Esperanza_Test77@mailinator.com"
    ],
    "emergencyContact": {
      "name": "Lina Streich",
      "phone": {
        "type": "other",
        "number": "US+8899746991",
        "ext": null
      },
      "email": "Lina_Strom87@mailinator.com",
      "relationship": "suscipit",
      "spokenLanguage": "gv"
    },
    "credentials": [
      {
        "schoolType": "university",
        "schoolName": "quo-eaque-nemo",
        "country": "VI",
        "programName": "velit",
        "status": "NotCompleted",
        "completionDate": "2016-08-07",
        "credentialType": "university-degree",
        "supportingDocuments": [
          {
            "id": "00000000-0000-00C0-0000-0000C0000001",
            "link": "https://somelinktodocument",
            "name": "my-university-proof.pdf",
            "mimeType": "application/pdf",
            "uploaded": "2017-12-08T16:19:02.3269001Z",
            "uploadedBy": "Beth Smith"
          }
        ]
      },
      {
        "schoolType": "college",
        "schoolName": "sit-qui-omnis",
        "country": "UZ",
        "programName": null,
        "status": "InProgress",
        "completionDate": "2016-03-01",
        "credentialType": "college-other",
        "supportingDocuments": [
          {
            "id": "00000000-0000-0F00-0000-000000000006",
            "link": "https://somelinktodocument",
            "name": "my-college-proof.pdf",
            "mimeType": "application/pdf",
            "uploaded": "2017-12-08T16:19:02.3269001Z",
            "uploadedBy": "Beth Smith"
          }
        ]
      },
      {
        "schoolType": "secondary",
        "schoolName": "rerum-nihil-necessitatibus",
        "country": "AD",
        "programName": "fuga",
        "status": "InProgress",
        "completionDate": "2014-12-21",
        "credentialType": "secondary-other",
        "supportingDocuments": [
          {
            "id": "00000C00-0000-0000-0000-000000000000",
            "link": "https://somelinktodocument",
            "name": "my-secondary-proof.pdf",
            "mimeType": "application/pdf",
            "uploaded": "2017-12-08T16:19:02.3269001Z",
            "uploadedBy": "Beth Smith"
          }
        ]
      }
    ],
    "proficiencies": [
      {
        "type": "eap",
        "otherName": null,
        "score": "64",
        "completionDate": "2017-11-05",
        "subScores": [],
        "supportingDocuments": []
      },
      {
        "type": "ielts",
        "otherName": null,
        "score": "71",
        "completionDate": "2017-10-19",
        "supportingDocuments": [
          {
            "id": "00000000-0000-0000-0000-000000000001",
            "link": "https://somelinktodocument",
            "name": "my-testscore-pg1.pdf",
            "mimeType": "application/pdf",
            "uploaded": "2017-12-08T16:22:02.3269001Z",
            "uploadedBy": "Beth Smith"
          },
          {
            "id": "00000000-0000-0A00-0000-00000000000",
            "link": "https://somelinktodocument",
            "name": "my-testscore-pg2.pdf",
            "mimeType": "application/pdf",
            "uploaded": "2017-12-08T16:22:32.3269001Z",
            "uploadedBy": "Beth Smith"
          }
        ]
      },
      {
        "type": "eap",
        "otherName": null,
        "score": "94",
        "completionDate": "2015-02-05",
        "subScores": [],
        "supportingDocuments": []
      }
    ]
  },
  "selections": [
    {
      "term": {
        "applicationCycle": 2018,
        "code": "fall",
        "startDate": "2018-08-01",
        "endDate": "2018-11-30"
      },
      "program": {
        "code": "TST1ESL1",
        "title": "ESL Program 1",
        "credential": "other",
        "internationalProgramType": "Esl"
      },
      "preferredCampusCode": null,
      "preferredIntakeId": null,
      "intakeId": null,
      "intakeSisIdentifier": null,
      "choiceNumber": -1,
      "futureProgram": {
        "code": "TST103",
        "title": "Other 3",
        "credential": "other",
        "internationalProgramType": "Normal"
      },
      "decision": {
        "state": "declined",
        "declineReasonCode": "alternateoffer",
        "declineReasonOther": null
      }
    },
    {
      "term": {
        "applicationCycle": 2016,
        "code": "fall",
        "startDate": "2016-08-01",
        "endDate": "2016-11-30"
      },
      "program": {
        "code": "TST1O2",
        "title": "Other 2",
        "credential": "other",
        "internationalProgramType": "Normal"
      },
      "preferredCampusCode": null,
      "preferredIntakeId": null,
      "intakeId": null,
      "intakeSisIdentifier": null,
      "choiceNumber": 1,
      "futureProgram": null,
	    "decision": null
    },
    {
      "term": {
        "applicationCycle": 2018,
        "code": "fall",
        "startDate": "2018-08-01",
        "endDate": "2018-11-30"
      },
      "program": {
        "code": "TST1DG1",
        "title": "Degree 1",
        "credential": "degree",
        "internationalProgramType": "Normal"
      },
      "preferredCampusCode": null,
      "preferredIntakeId": null,
      "intakeId": null,
      "intakeSisIdentifier": null,
      "choiceNumber": 2,
	  "decision": null
    }
  ],
  "referrals": {
    "exchangePartner": {
      "name": "Test College 1",
      "sisIdentifier": "TST1"
    },
    "friend": {
      "name": "Alice Smith",
      "email": "alicesmith@example.com",
      "studentId": "SDF123GB3"
    }
  },
  "applicationUrl": "https://international.ocas.ca/college/c/c921f1c6-ce09-43d1-a3ed-12dda3cbc706/applications/2cdc89de-3160-e811-80c3-0003ffb4c403",
  "applicationEnglishProficiency": "EnglishFirstLanguage",  
  "screeningStatus": "Screened",
  "screened": null,
  "submitted": "2017-12-09T11:19:46.6378594Z",
  "created": "2017-12-08T17:19:02.3269001Z",
  "updated": "2017-12-10T11:19:46.6378594Z",
  "by": "Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst",
  "timestamp": "2017-12-09T11:19:46.6378594Z"
}
```

#### ApplicationFull Submitted XML ####

```XML
<root>
  <id>85aee8dc-3bdc-e711-8737-e4b318b38df4</id>
  <number>X1485152</number>
  <agency>
    <name>Agency Test</name>
    <sisIdentifier>ABC123</sisIdentifier>
    <id>083d06b1-4224-4003-919a-fd9fedff428a</id>
  </agency>
  <applicant>
    <id>7036e524-305c-4fb6-b45c-61a9f828f35c</id>
    <number>X1185682</number>
    <version>2</version>
    <created>2017-12-08T17:19:02.3269001Z</created>
    <legalName>
      <firstName>Esperanza</firstName>
      <middleNames>
        <item>Jon</item>
        <item>Al</item>
      </middleNames>
      <lastName>Medhurst</lastName>
      <prefix />
      <suffix />
    </legalName>
    <dateOfBirth>1908-03-02</dateOfBirth>
    <canadianStatus>none</canadianStatus>
    <primaryCitizenshipCountry>ET</primaryCitizenshipCountry>
    <countryOfBirth>ET</countryOfBirth>
    <primaryLanguage>EN</primaryLanguage>
    <passportNumber>AB1234567</passportNumber>
    <fullLegalName>Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst</fullLegalName>
    <casualNames>
      <item>
        <firstName>Lexus</firstName>
        <middleNames />
        <lastName>Abe</lastName>
        <prefix />
        <suffix />
      </item>
    </casualNames>
    <gender>female</gender>
    <mailingAddress>
      <street>083 Ismael Lock</street>
      <apartment>4579</apartment>
      <city>Sybletown</city>
      <province />
      <country>BS</country>
      <postalCode>16178</postalCode>
    </mailingAddress>
    <currentAddress>
      <street>35775 Jessica Street</street>
      <apartment>59129</apartment>
      <city>South Sandrine</city>
      <province />
      <country>TW</country>
      <postalCode>97474</postalCode>
    </currentAddress>
    <phones>
      <item>
        <type>home</type>
        <number>US+19083680301</number>
        <ext />
      </item>
      <item>
        <type>mobile</type>
        <number>US+15259228253</number>
        <ext />
      </item>
    </phones>
    <emails>
      <item>Esperanza77@mailinator.com</item>
      <item>Esperanza_Test77@mailinator.com</item>
    </emails>
    <emergencyContact>
      <name>Lina Streich</name>
      <phone>
        <type>other</type>
        <number>US+8899746991</number>
        <ext />
      </phone>
      <email>Lina_Strom87@mailinator.com</email>
      <relationship>suscipit</relationship>
      <spokenLanguage>gv</spokenLanguage>
    </emergencyContact>
    <credentials>
      <item>
        <schoolType>university</schoolType>
        <schoolName>quo-eaque-nemo</schoolName>
        <country>VI</country>
        <programName>velit</programName>
        <status>NotCompleted</status>
        <completionDate>2016-08-07</completionDate>
        <credentialType>university-degree</credentialType>
        <supportingDocuments>
          <item>
            <id>00000000-0000-00C0-0000-0000C0000001</id>
            <link>https://somelinktodocument</link>
            <name>my-university-proof.pdf</name>
            <mimeType>application/pdf</mimeType>
            <uploaded>2017-12-08T16:19:02.3269001Z</uploaded>
            <uploadedBy>Beth Smith</uploadedBy>
          </item>
        </supportingDocuments>
      </item>
      <item>
        <schoolType>college</schoolType>
        <schoolName>sit-qui-omnis</schoolName>
        <country>UZ</country>
        <programName />
        <status>InProgress</status>
        <completionDate>2016-03-01</completionDate>
        <credentialType>college-other</credentialType>
        <supportingDocuments>
          <item>
            <id>00000000-0000-0F00-0000-000000000006</id>
            <link>https://somelinktodocument</link>
            <name>my-college-proof.pdf</name>
            <mimeType>application/pdf</mimeType>
            <uploaded>2017-12-08T16:19:02.3269001Z</uploaded>
            <uploadedBy>Beth Smith</uploadedBy>
          </item>
        </supportingDocuments>
      </item>
      <item>
        <schoolType>secondary</schoolType>
        <schoolName>rerum-nihil-necessitatibus</schoolName>
        <country>AD</country>
        <programName>fuga</programName>
        <status>InProgress</status>
        <completionDate>2014-12-21</completionDate>
        <credentialType>secondary-other</credentialType>
        <supportingDocuments>
          <item>
            <id>00000C00-0000-0000-0000-000000000000</id>
            <link>https://somelinktodocument</link>
            <name>my-secondary-proof.pdf</name>
            <mimeType>application/pdf</mimeType>
            <uploaded>2017-12-08T16:19:02.3269001Z</uploaded>
            <uploadedBy>Beth Smith</uploadedBy>
          </item>
        </supportingDocuments>
      </item>
    </credentials>
    <proficiencies>
      <item>
        <type>eap</type>
        <otherName />
        <score>64</score>
        <completionDate>2017-11-05</completionDate>
        <subScores />
        <supportingDocuments />
      </item>
      <item>
        <type>ielts</type>
        <otherName />
        <score>71</score>
        <completionDate>2017-10-19</completionDate>
        <supportingDocuments>
          <item>
            <id>00000000-0000-0000-0000-000000000001</id>
            <link>https://somelinktodocument</link>
            <name>my-testscore-pg1.pdf</name>
            <mimeType>application/pdf</mimeType>
            <uploaded>2017-12-08T16:22:02.3269001Z</uploaded>
            <uploadedBy>Beth Smith</uploadedBy>
          </item>
          <item>
            <id>00000000-0000-0A00-0000-00000000000</id>
            <link>https://somelinktodocument</link>
            <name>my-testscore-pg2.pdf</name>
            <mimeType>application/pdf</mimeType>
            <uploaded>2017-12-08T16:22:32.3269001Z</uploaded>
            <uploadedBy>Beth Smith</uploadedBy>
          </item>
        </supportingDocuments>
      </item>
      <item>
        <type>eap</type>
        <otherName />
        <score>94</score>
        <completionDate>2015-02-05</completionDate>
        <subScores />
        <supportingDocuments />
      </item>
    </proficiencies>
  </applicant>
  <selections>
    <item>
      <term>
        <applicationCycle>2018</applicationCycle>
        <code>fall</code>
        <startDate>2018-08-01</startDate>
        <endDate>2018-11-30</endDate>
      </term>
      <program>
        <code>TST1ESL1</code>
        <title>ESL Program 1</title>
        <credential>other</credential>
        <internationalProgramType>Esl</internationalProgramType>
      </program>
      <preferredCampusCode />
      <preferredIntakeId />
      <intakeId />
      <intakeSisIdentifier />
      <choiceNumber>-1</choiceNumber>
      <futureProgram>
        <code>TST103</code>
        <title>Other 3</title>
        <credential>other</title>
        <internationalProgramType>Normal</internationalProgramType>
      </futureProgram>
	    <decision>
        <state>declined</state>
        <declineReasonCode>alternateoffer</declineReasonCode>
        <declineReasonOther />
      </decision>
    </item>
    <item>
      <term>
        <applicationCycle>2016</applicationCycle>
        <code>fall</code>
        <startDate>2016-08-01</startDate>
        <endDate>2016-11-30</endDate>
      </term>
      <program>
        <code>TST1O2</code>
        <title>Other 2</title>
        <credential>other</credential>
        <internationalProgramType>Normal</internationalProgramType>
      </program>
      <preferredCampusCode />
      <preferredIntakeId />
      <intakeId />
      <intakeSisIdentifier />
      <futureProgram />
      <choiceNumber>1</choiceNumber>
	  <decision />
    </item>
    <item>
      <term>
        <applicationCycle>2018</applicationCycle>
        <code>fall</code>
        <startDate>2018-08-01</startDate>
        <endDate>2018-11-30</endDate>
      </term>
      <program>
        <code>TST1DG1</code>
        <title>Degree 1</title>
        <credential>degree</credential>
        <internationalProgramType>Normal</internationalProgramType>
      </program>
      <preferredCampusCode />
      <preferredIntakeId />
      <intakeId />
      <intakeSisIdentifier />
      <choiceNumber>2</choiceNumber>
	  <decision />
    </item>
  </selections>
  <applicationUrl>https://international.ocas.ca/college/c/c921f1c6-ce09-43d1-a3ed-12dda3cbc706/applications/2cdc89de-3160-e811-80c3-0003ffb4c403</applicationUrl>
  <applicationEnglishProficiency>EnglishFirstLanguage</applicationEnglishProficiency>
  <screeningStatus>Screened</screeningStatus>
  <screened />
  <referrals>
    <exchangePartner>
      <name>Test College 1</name>
      <sisIdentifier>TST1</sisIdentifier>
    </exchangePartner>
    <friend>
      <name>Alice Smith</name>
      <email>alicesmith@example.com</email>
      <studentId>SDF123GB3</studentId>
    </friend>
  </referrals>  
  <submitted>2017-12-09T11:19:46.6378594Z</submitted>
  <created>2017-12-08T17:19:02.3269001Z</created>
  <updated>2017-12-10T11:19:46.6378594Z</updated>  
  <by>Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst</by>
  <timestamp>2017-12-09T11:19:46.6378594Z</timestamp>
</root>
```

### Application ###

Used by:
- SisInboundEventType.ApplicationUpdated
- ~~SisInboundEventType.ProgramSelectionsUpdated~~ (deprecated)

#### Application Submitted JSON ####

```JSON
{
  "id": "85aee8dc-3bdc-e711-8737-e4b318b38df4",
  "number": "X1485152",
  "agency": {
    "name": "Agency Test",
    "sisIdentifier": "ABC123",
    "id": "083d06b1-4224-4003-919a-fd9fedff428a"
  },  
  "selections": [
    {
      "term": {
        "applicationCycle": 2018,
        "code": "fall",
        "startDate": "2018-08-01",
        "endDate": "2018-11-30"
      },
      "program": {
        "code": "TST1ESL1",
        "title": "ESL Program 1",
        "credential": "other",
        "internationalProgramType": "Esl"
      },
      "preferredCampusCode": null,
      "preferredIntakeId": null,
      "intakeId": null,
      "intakeSisIdentifier": null,
      "futureProgram": null,
      "choiceNumber": -1,
	  "decision": {
		"state": "declined",
		"declineReasonCode": "alternateoffer",
		"declineReasonOther": null
	  }
    },
    {
      "term": {
        "applicationCycle": 2016,
        "code": "fall",
        "startDate": "2016-08-01",
        "endDate": "2016-11-30"
      },
      "program": {
        "code": "TST1O2",
        "title": "Other 2",
        "credential": "other",
        "internationalProgramType": "Normal"
      },
      "preferredCampusCode": null,
      "preferredIntakeId": null,
      "intakeId": null,
      "intakeSisIdentifier": null,
      "futureProgram": null,
      "choiceNumber": 1,
	  "decision": null
    },
    {
      "term": {
        "applicationCycle": 2018,
        "code": "fall",
        "startDate": "2018-08-01",
        "endDate": "2018-11-30"
      },
      "program": {
        "code": "TST1DG1",
        "title": "Degree 1",
        "credential": "degree",
        "internationalProgramType": "Normal"
      },
      "preferredCampusCode": null,
      "preferredIntakeId": null,
      "intakeId": null,
      "intakeSisIdentifier": null,
      "futureProgram": null,
      "choiceNumber": 2,
	  "decision": null
    }
  ],
  "referrals": {
    "exchangePartner": {
      "name": "Test College 1",
      "sisIdentifier": "TST1"
    },
    "friend": {
      "name": "Alice Smith",
      "email": "alicesmith@example.com",
      "studentId": "SDF123GB3"
    }
  },
  "applicationUrl": "https://international.ocas.ca/college/c/c921f1c6-ce09-43d1-a3ed-12dda3cbc706/applications/2cdc89de-3160-e811-80c3-0003ffb4c403",
  "applicationEnglishProficiency": "applicationEnglishFirstLanguage",  
  "screeningStatus": "screened",
  "screened": null,
  "submitted": "2017-12-09T11:19:46.6378594Z",
  "created": "2017-12-08T17:19:02.3269001Z",
  "by": "Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst",
  "timestamp": "2017-12-09T11:19:46.6378594Z"
}
```

#### Application XML ####

```XML
<root>
  <id>85aee8dc-3bdc-e711-8737-e4b318b38df4</id>
  <number>X1485152</number>
  <agency>
    <name>Agency Test</name>
    <sisIdentifier>ABC123</sisIdentifier>
    <id>083d06b1-4224-4003-919a-fd9fedff428a</id>
  </agency>  
  <selections>
    <item>
      <term>
        <applicationCycle>2018</applicationCycle>
        <code>fall</code>
        <startDate>2018-08-01</startDate>
        <endDate>2018-11-30</endDate>
      </term>
      <program>
        <code>TST1ESL1</code>
        <title>ESL Program 1</title>
        <credential>other</credential>
        <internationalProgramType>Esl</internationalProgramType>
      </program>
      <preferredCampusCode />
      <preferredIntakeId />
      <intakeId />
      <intakeSisIdentifier />
      <choiceNumber>-1</choiceNumber>
      <futureProgram />
	  <decision>
		<state>declined</state>
		<declineReasonCode>alternateoffer</declineReasonCode>
		<declineReasonOther />
	  </decision>
    </item>
    <item>
      <term>
        <applicationCycle>2016</applicationCycle>
        <code>fall</code>
        <startDate>2016-08-01</startDate>
        <endDate>2016-11-30</endDate>
      </term>
      <program>
        <code>TST1O2</code>
        <title>Other 2</title>
        <credential>other</credential>
        <internationalProgramType>Normal</internationalProgramType>
      </program>
      <preferredCampusCode />
      <preferredIntakeId />
      <intakeId />
      <intakeSisIdentifier />
      <choiceNumber>1</choiceNumber>
      <futureProgram />
	  <decision />
    </item>
    <item>
      <term>
        <applicationCycle>2018</applicationCycle>
        <code>fall</code>
        <startDate>2018-08-01</startDate>
        <endDate>2018-11-30</endDate>
      </term>
      <program>
        <code>TST1DG1</code>
        <title>Degree 1</title>
        <credential>degree</credential>
        <internationalProgramType>Normal</internationalProgramType>
      </program>
      <preferredCampusCode />
      <preferredIntakeId />
      <intakeId />
      <intakeSisIdentifier />
      <choiceNumber>2</choiceNumber>
      <futureProgram />
	  <decision />
    </item>
  </selections>
  <applicationUrl>https://international.ocas.ca/college/c/c921f1c6-ce09-43d1-a3ed-12dda3cbc706/applications/2cdc89de-3160-e811-80c3-0003ffb4c403</applicationUrl>
  <applicationEnglishProficiency>EnglishFirstLanguage</applicationEnglishProficiency>
  <screeningStatus>Screened</screeningStatus>
  <screened />
  <referrals>
    <exchangePartner>
      <name>Test College 1</name>
      <sisIdentifier>TST1</sisIdentifier>
    </exchangePartner>
    <friend>
      <name>Alice Smith</name>
      <email>alicesmith@example.com</email>
      <studentId>SDF123GB3</studentId>
    </friend>
  </referrals>  
  <submitted>2017-12-09T11:19:46.6378594Z</submitted>
  <created>2017-12-08T17:19:02.3269001Z</created>
  <by>Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst</by>
  <timestamp>2017-12-09T11:19:46.6378594Z</timestamp>
</root>
```

### Appendix: ApplicantCollegeDetails ###

#### ApplicantCollegeDetails JSON ####

```JSON
{
  "number": "X12345",
  "studentId": "SID-1234"
}
```

#### ApplicantCollegeDetails XML ####

```XML
<root>
  <number>X12345</number>
  <studentId>SID-1234</studentId>
</root>
```

### CreateOffer ###

#### CreateOffer JSON ####

```JSON
{
  "applicationNumber" : "X1484934",
  "campusCode" : "C4",
  "deliveryOption" : "fulltime",
  "programCode" : "TST1DG5",
  "startDate" : "2018-06-25",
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
  "hasFinancialAid": true,
  "financialAidDescription": "Acme Scholarship",
  "conditions": [
    {
      "offerConditionType": "eslcomplete"
    },
    {
      "offerConditionType": "other",
      "other": "Must get straight A's"
    }
  ],
  "customOfferLetter" : {
    "data": "[base 64 encoded string]",
    "name": "filename.pdf",
    "mimeType": "application/pdf",
    "length": 96041
  },
  "futureIntake": null,
  "futureProgram": null
}
```

#### CreateOffer XML ####

```XML
<root>
  <applicationNumber>X1484934</applicationNumber>
  <campusCode>C4</campusCode>
  <deliveryOption>fulltime</deliveryOption>
  <programCode>TST1DG5</programCode>
  <startDate>2018-06-25</startDate>
  <isPreAdmit>false</isPreAdmit>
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
  <customOfferLetter>
    <data>[base 64 encoded string]</data>
    <name>filename.pdf</name>
    <mimeType>application/pdf</mimeType>
    <length>96041</length>
  </customOfferLetter>
  <futureIntake />
  <futureProgram />
</root>
```

### OfferCreated ###

#### OfferCreated JSON ####

```JSON
{
  "applicationNumber" : "X1484934",
  "campusCode" : "C4",
  "deliveryOption" : "fulltime",
  "programCode" : "TST1DG5",
  "intakeId": null,
  "intakeSisIdentifier": null,
  "state" : "Sent",
  "startDate" : "2018-06-25",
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
  "hasFinancialAid": true,
  "financialAidDescription": "Acme Scholarship",
  "conditions": [
    {
      "offerConditionType": "eslcomplete"
    },
    {
      "offerConditionType": "other",
      "other": "Must get straight A's"
    }
  ],
  "offerLetter" : {
    "id": "00000000-0000-0000-0000-000000000000",
    "link": "https://someurltodownloadfile",
    "name": "myofferletter.pdf",
    "mimeType": "application/pdf",
    "uploaded": "2018-12-08T16:22:01Z",
    "uploadedBy": "Jane Smith"
  },
  "timestamp" : "2018-03-07T16:22:02Z",
  "by" : "Beth MacDonald"
}
```

#### OfferCreated XML ####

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
</root>
```

### OfferPaymentReceipt ###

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

### RevokeOffer ###

#### RevokeOffer JSON ####

```JSON
{
  "applicationNumber": "X1484937",
  "campusCode": "main",
  "deliveryOption": "fulltime",
  "programCode": "TSTA01",
  "startDate": "2018-08-17",
  "revokeType": "other",
  "otherReason" : "something that isn't covered in the list of common responses"
}
```

#### RevokeOffer XML ####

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