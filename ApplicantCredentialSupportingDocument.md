### `ApplicantCredentialSupportingDocument` Data model ###

| Property              | Type                                                       |
| --------------------- | ---------------------------------------------------------- |
| type                  | _string_ (Code from [SupportingDocumentType Lookup](supportingdocumenttype))     |
| category              | _string_ (Category from [SupportingDocumentType Lookup](supportingdocumenttype)) |
| binaryDocuments       | Array[1..10] of [BinaryDocument](binarydocument)          |
| levelAchievedType*     | _[nullable] string_ (min 1, max 50)   ([LevelAchievedType Lookup](levelAchievedType)    |
| accreditedInstitution* | _[nullable] boolean_                                                                 |

_*Note: Those columns are only going to have data when education assessment feature is on and the Applicant info is included in ApplicationFull model._

**_Example:_**

```JSON
{
  "type" : "provisionalcertificate",
  "category" : "credential-university",
  "binaryDocuments": [{}],
  "levelAchievedType": "2years",
  "accreditedInstitution": false
}
```

***

[Back to Event Data Model list](Data-Models)