### `UpdateProgram` Data model ###

| Property                      | Type                                           |
| ------------------------      | ---------------------------------------------- |
| code                          | _string_ (min 1, max 10)                       |
| collegeUrl                    | _[nullable] string_ (min 5, max 255)           |
| title                         | _string_ (min 1, max 255)                      |
| apsNumber                     | _[nullable] string_ (Min 1, Max 6)             |
| ccdoCode                      | _[nullable] string_ (Min 1, Max 11)            |
| internshipType                | _string_ ([InternshipType Lookup](internshipType))            |
| internshipDescription         | _[nullable] string_ (Min 1, Max 100)           |
| isCompetitive                 | _boolean_                                      |
| isExchange                    | _boolean_                                      |
| ministryCode                  | _[nullable] string_ (Min 1, Max 6)             |
| isFutureProgramEligible       | _boolean_                                      |
| futureProgramType             | _string_ ([FutureProgramType Lookup](futureprogramtype))         |
| futurePrograms                | Array[0..5] of _string_                        |
| admissionRequirementsUrl      | _[nullable] string_ (min 5, max 255) Required if admissionRequirementsContent is supplied           |
| admissionRequirementsContent  | _string_ (min 1, max 2500)                     |
| programCategoryType           | _[nullable] string_ ([ProgramCategoryType Lookup](programcategorytype))  |

**_Note_**

- if you provide a different code here than in the route (programs/{code}), than it will attempt to update the
program code (still has to be unique).
- If isFutureProgramEligible is false futureProgramType should be null

**_Example:_**

```JSON
{
  "code": "BUS101",
  "collegeUrl": "https://www.ocas.ca",
  "title": "Some Test Program",
  "apsNumber": "apsNumber",
  "ccdoCode": "ccdoCode",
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
  "programCategoryType": "media"
}
```

***

[Back to Event Data Model list](Data-Models)