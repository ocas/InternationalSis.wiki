| Property            | Type                                                                        |
| ------------------- | --------------------------------------------------------------------------- |
| schoolType          | _string_      ([Lookup](/ocas/InternationalSis/wiki/schooltype))                                       |
| schoolName          | _string_ (min 1, max 100)                                                   |
| country             | _string_ ISO3166-1 alpha-2 [see mappings](/ocas/InternationalSis/wiki/country-and-provinces)           |
| programName         | _[nullable] string_ (min 1, max 80)                                         |
| status              | _string_ ([Lookup](/ocas/InternationalSis/wiki/educationcredentialstatus))                             |
| completionDate      | _[nullable] string_ date string in format `yyyy-MM-dd`                      |
| credentialType      | _[nullable] string_ ([Lookup](/ocas/InternationalSis/wiki/educationcredentialtype))                    |
| supportingDocuments | Array[1..10] of [ApplicantSupportingDocument](/ocas/InternationalSis/wiki/applicantsupportingdocument) |

**_Example:_**

```JSON
{
  "schoolType": "college",
  "schoolName": "Some School Name",
  "country": "AI",
  "programName": "Something",
  "status": "Completed",
  "completionDate": "2016-04-30",
  "credentialType": null,
  "supportingDocuments": [{}]
}
```