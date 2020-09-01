### `ProgramFull` Data model ###

| Property                      | Type                                           |
| ------------------------      | ---------------------------------------------- |
| code                          | _string_ (min 1, max 10)                       |
| collegeUrl                    | _string_ (min 5, max 255)                      |
| title                         | _string_ (min 1, max 255)                      |
| apsNumber                     | _string_                                       |
| ccdoCode                      | _string_                                       |
| credential                    | _string_ ([ProgramCredentialType Lookup](programcredentialtype))     |
| internationalProgramType      | _string_ ([InternationalProgramType Lookup](internationalprogramtype))  |
| internshipType                | _string_ ([InternshipType Lookup](internshipType))            |
| internshipDescription         | _string_                                       |
| isCompetitive                 | _boolean_                                      |
| isExchange                    | _boolean_                                      |
| ministryCode                  | _string_                                       |
| isFutureProgramEligible       | _boolean_                                      |
| futureProgramType             | _string_ ([FutureProgramType Lookup](futureprogramtype))         |
| futurePrograms                | Array[0..5] of _string_                        |
| admissionRequirementsUrl      | _string_ (min 5, max 255)                      |
| admissionRequirementsContent  | _string_ (min 1, max 2500)                     |
| hasSupplementalAdmissionRequirements            | _[nullable] boolean_                       |
| levelOfStudyType              | _string_ ([LevelOfStudyType Lookup](levelofstudytype))       |
| programCategoryType           | _string_ ([ProgramCategoryType Lookup](programcategorytype)) |

**_Note_**

- If isFutureProgramEligible is false futureProgramType should be null
- credential and internationalProgramType cannot be changed after program is created

**_Example:_**

```JSON
{
  "code": "X1423",
  "collegeUrl": "https://www.ocas.ca",
  "title": "Some Test Program",
  "apsNumber": "apsNumber",
  "ccdoCode": "ccdoCode",
  "credential": "diploma",
  "internationalProgramType": "Normal",
  "internshipType": "optional",
  "internshipDescription": "",
  "isCompetitive": true,
  "isExchange": false,
  "ministryCode": "ministryCode",
  "isFutureProgramEligible": false,
  "futureProgramType": null,
  "futurePrograms": [],
  "admissionRequirementsUrl": "https://www.ocas.ca",
  "admissionRequirementsContent": "Content",
  "hasSupplementalAdmissionRequirements": true,
  "levelOfStudyType": "apprenticeship",
  "programCategoryType": "media"
}
```

***

[Back to Event Data Model list](Data-Models)