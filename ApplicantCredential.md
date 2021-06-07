### `ApplicantCredential` Data model ###

| Property             | Type                                                                       | Notes                                                              |
| -------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| applicantCredentialId                  | _[nullable] string_ guid                                                                                                                 |
| schoolType           | _string_      ([SchoolType Lookup](schooltype))                            |                                                                    |
| schoolName           | _string_ (min 1, max 100)                                                  |                                                                    |
| city                 | _string_ (min 1, max 30)                                                   |                                                                    |
| country              | _string_ ISO3166-1 alpha-2 [see Country and Provinces mappings](country-and-provinces)           |                                                                    |
| province             | _string_ ISO3166-1 alpha-2 [see Country and Provinces mappings](country-and-provinces)           |                                                                    |
| programName          | _[nullable] string_ (min 1, max 80)                                        |                                                                    |
| status               | _string_ ([EducationCredentialStatus Lookup](educationcredentialstatus))                             |                                                                    |
| startDate            | _[nullable] string_ date string in format `yyyy-MM-dd`                     |                                                                    |
| completionDate       | _[nullable] string_ date string in format `yyyy-MM-dd`                     | Expected date of completion (in progress status)                   |
| actualCompletionDate | _[nullable] string_ date string in format `yyyy-MM-dd`                     | Date of completion (all other statuses)                            |
| lengthOfStudy        | _decimal(18,1)_                                                            | Length (years) of study between startDate and actualCompletionDate |
| credentialType       | _[nullable] string_ ([EducationCredentialType Lookup](educationcredentialtype))                    |                                                                    |
| deleted              | _boolean_                                                                  | Soft-deleted items are included only if there is a school-specific assessment tied to that school on that college's application |
| supportingDocuments  | Array[1..10] of [ApplicantCredentialSupportingDocument *](applicantcredentialsupportingdocument) |                                                                    |
| schoolAssessment     | _[nullable] SchoolAssessment_ [SchoolAssessment](schoolAssessment)          | Only be present when [Applicant](applicant) is included in [ApplicationFull](applicationFull) and an assessment was created.  |
| sisSchoolIdentifier | _[nullable] string_ (min 0, max 255 )       |

_*Note: ApplicantCredentialSupportingDocument inherits from ApplicantSupportingDocument_  
_*Note: `city` may be null for existing records but will be required when creating new records_

**_Example:_**

```JSON
{
  "applicantCredentialId": "7036e524-305c-4fb6-b45c-61a9f828f35c",
  "schoolType": "college",
  "schoolName": "Some School Name",
  "city": "School City",
  "country": "AI",
  "programName": "Something",
  "status": "Completed",
  "completionDate": "2016-04-30",
  "credentialType": null,
  "deleted": false,
  "supportingDocuments": [{}],
  "actualCompletionDate": "2025-04-30",
  "province": "ON",
  "lengthOfStudy": 1.5,
  "startDate": "2020-05-01",
  "schoolAssessment": null,
  "sisSchoolIdentifier": null
}
```

***

[Back to Event Data Model list](Data-Models)