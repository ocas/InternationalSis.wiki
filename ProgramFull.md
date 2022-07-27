### `ProgramFull` Data model ###

| Property                      | Type                                           | Description                      |
| ------------------------      | ---------------------------------------------- |--------------------------------- |
| code                          | _string_ (min 1, max 10)                       | Unique code used to identify the Program	|
| collegeUrl                    | _string_ (min 5, max 255)                      |
| title                         | _string_ (min 1, max 255)                      | Name/title of the Program |
| apsNumber                     | _[nullable] string_ (min 1, max 6)             | Ministry APS number 	|
| ccdoCode                      | _[nullable] string_ (min 1, max 11)            | Ministry approved 5 digit CCDO code |	
| credential                    | _string_ ([ProgramCredentialType Lookup](programcredentialtype))     | Credential type |
| internationalProgramType      | _string_ ([InternationalProgramType Lookup](internationalprogramtype))  | Program Type   |
| internshipType                | _string_ ([InternshipType Lookup](internshipType))            | Internship/practical work experience option |
| internshipDescription         | _[nullable] string_ (min 1, max 100)           | Type of internship/practical work experience |
| isCompetitive                 | _boolean_                                      | Is Program highly competitive |
| isExchange                    | _boolean_                                      | Is Program an exchange program |
| ministryCode                  | _[nullable] string_ (min 1, max 6)             | Ministry issued code (MCU)
| isFutureProgramEligible       | _boolean_                                      | Can a future program be selected for this program |
| futureProgramType             | _string_ ([FutureProgramType Lookup](futureprogramtype))         | Future program selection options: All, None, Some |
| futurePrograms                | Array[0..5] of _string_                        | List of future programs (by program code) |
| admissionRequirementsUrl      | _[nullable] string_ (min 5, max 255)  (Check Note)           | URL for admission requirements |
| admissionRequirementsContent  | _[nullable] string_ (min 1, max 2500) (Check Note)           | Display content for admission requirements |
| hasSupplementalAdmissionRequirements            | _[nullable] boolean_                       | Does program have supplemental admission requirements |
| levelOfStudyType              | _string_ ([LevelOfStudyType Lookup](levelofstudytype))       | Level of Study |
| programCategoryType           | _[nullable] string_ ([ProgramCategoryType Lookup](programcategorytype)) | Program Category |

**_Note_**

- If isFutureProgramEligible is false futureProgramType should be null
- credential and internationalProgramType cannot be changed after program is created (for more details, please contact OCAS)
- admissionRequirementsUrl is required when admissionRequirementsContent is provided
- futurePrograms is used base in the ([FutureProgramType Lookup](futureprogramtype))
- A program can only be deleted when there are no intakes linked to that program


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