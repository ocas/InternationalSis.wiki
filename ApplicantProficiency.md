### `ApplicantProficiency` Data model ###

| Property            | Type                                                                           |
| ------------------- | ------------------------------------------------------------------------------ |
| type                | _string_ ([TestType Lookup](testtype))                                                 |
| otherName           | _[nullable] string_ (min 1, max 80)                                            |
| score               | _[nullable] string_ (min 1, max 80)                                            |
| completionDate      | _[nullable] string_ date string in format `yyyy-MM-dd`                         |
| deleted             | _boolean_                                                                      | 
| subScores           | Array[0 or 4] of [ApplicantProficiencySubScore](applicantproficiencysubscore) |
| supportingDocuments | Array[0..10] of [ApplicantSupportingDocument](applicantsupportingdocument)    |

**_Example:_**

```JSON
{
  "type": "melab",
  "otherName": null,
  "score": "50",
  "completionDate": "2017-01-28",
  "deleted": false,
  "subScores": [],
  "supportingDocuments": []
}
```

***

[Back to Event Data Model list](Data-Models)