### `Applicant` Data model ###

| Property                  | Type                                                                       |
| ------------------------- | -------------------------------------------------------------------------- |
| id                        | _string_ guid                                                              |
| number                    | _string_ (min 1, max 20) the Applicant Number (not Application Number)     |
| version                   | number (used for historical profile tracking)                              |
| created                   | _string_ ISO 8601 Date Formatted String                                    |
| updated                   | _string_ ISO 8601 Date Formatted String                                    |
| legalName                 | [ApplicantName](applicantname)                                             |
| dateOfBirth               | _string_ date string in format `yyyy-MM-dd`                                |
| canadianStatus            | [CanadianStatus](canadianstatus)                                           |
| primaryCitizenshipCountry | _string_ ISO3166-1 alpha-2 [see Country and Provinces Lookup](country-and-provinces)           |
| countryOfBirth            | _string_ ISO3166-1 alpha-2 [see Country and Provinces Lookup](country-and-provinces)           |
| primaryLanguage           | _string_ ISO639-1 alpha-2 [see Languages Lookup](languages)                        |
| passportCountryOfIssue    | _string_ ISO3166-1 alpha-2 [see Country and Provinces Lookup](country-and-provinces)           |
| passportExpiryDate        | _string_ date string in format `yyyy-MM-dd`                                |
| passportNumber            | _string_ matches regular expression _[0-9A-Z]{1,20}_                       |
| fullLegalName             | _string_ (min 1, max 450)                                                  |
| uniqueClientIdentifier    | _[nullable] string_ (max 20)                                               |
| studyPermitExpiryDate     | _[nullable] string_ date string in format `yyyy-MM-dd`                     |
| casualNames               | Array[0..10] of [ApplicantName](applicantname)                             |
| gender                    | _string_ [Gender](gender)                                                  |
| studentId                 | _[nullable] string_                                                        |
| mailingAddress            | [Address](address)                                                         |
| currentAddress            | _[nullable]_ [Address](address)                                            |
| phones                    | Array[1..10] of [Phone](phone)                                             |
| emails                    | Array[1..10] of strings (each email, min 5, max 128)                       |
| emergencyContact          | [EmergencyContact](emergencycontact)                                       |
| credentials               | Array[1..10] of [ApplicantCredential](applicantcredential)                 |
| proficiencies             | Array[0..10] of [ApplicantProficiency](applicantproficiency)               |
| identificationDocuments   | Array[1..10] of [ApplicantSupportingDocument](applicantsupportingdocument) |
| visaDocuments             | Array[0..10] of [ApplicantSupportingDocument](applicantsupportingdocument) |
| otherDocuments            | Array[0..10] of [ApplicantSupportingDocument](applicantsupportingdocument) |
| timestamp                 | _string_ ISO 8601 Date Formatted String                                    |
| by                        | _string_ (min 1, max 255)                                                  |

**_Example:_**

Also See [ApplicationFull](applicationfull)

```JSON
 {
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
  }
```

***

[Back to Event Data Model list](Data-Models)