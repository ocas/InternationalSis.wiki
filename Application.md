### `Application` Data model ###

| Property                      | Type                                                    |
| ----------------------------- | ------------------------------------------------------- |
| id                            | _string_ guid                                           |
| number                        | _string_ (min 1, max 20) the Application Number         |
| state                         | _string_ ([ApplicationStates Lookup](applicationstates))                  |
| agency                        | [Agency](agency)                                        |
| referrals                     | [Referrals](referrals)                                  |
| created                       | _string_ ISO 8601 Date Formatted String                 |
| updated                       | _string_ ISO 8601 Date Formatted String                 |
| submitted                     | _string_ ISO 8601 Date Formatted String                 |
| screeningStatus               | _string_      ([ScreeningStatus Lookup](screeningstatus))               |
| screened                      | _[nullable] string_ ISO 8601 Date Formatted String      |
| selections                    | Array of [ProgramSelection](programselection)           |
| timestamp                     | _string_ ISO 8601 Date Formatted String                 |
| by                            | _string_ (min 1, max 255)                               |
| applicationEnglishProficiency | _string_     ([ApplicationEnglishProficiency Lookup](applicationenglishproficiency))  |
| applicationUrl                | _string_                                                        |
| declaredStudentId             | _[nullable] string_                                             |
| declaredEmail                 | _[nullable] string_                                             |
| screeningHistory              | Array[0..N] of [ScreeningStatusHistory](screeningstatushistory) |
| programRecommendations        | Array[0..N] of [ProgramRecommendation](programrecommendation) |
| userAssignments               | Array[0..N] of [ApplicationUserAssignment](applicationuserassignment) |
| educationAssessments          | Array[0..N] of [EducationAssessment](educationAssessment) |

### Selections ###

The program selections array after submission will only ever be added on (if there is room). We never delete or modify the program selections on an application that has been submitted.

Used by:
- SisInboundEventType.ApplicationUpdated
- ~~SisInboundEventType.ProgramSelectionsUpdated~~ (deprecated)

### Example: ###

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
  "timestamp": "2017-12-09T11:19:46.6378594Z",
  "screeningHistory": [],
  "programRecommendations": [],
  "userAssignments": []
}
```

#### Application XML ####
_For Sender/Receiver Clients Only_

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
  <screeningHistory></screeningHistory>
  <programRecommendations></programRecommendations>
  <userAssignments></userAssignments>
</root>
```

***

[Back to Event Data Model list](Data-Models)