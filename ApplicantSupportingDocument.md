### `ApplicantSupportingDocument` Data model ###

| Property        | Type                                                       |
| --------------- | ---------------------------------------------------------- |
| type            | _string_ (Code from [SupportingDocumentType Lookup](supportingdocumenttype))     |
| deleted         | _boolean_                                                  |
| category        | _string_ (Category from [SupportingDocumentType Lookup](supportingdocumenttype)) |
| binaryDocuments | Array[1..10] of [BinaryDocument](binarydocument)          |

**_Example:_**

```JSON
{
  "type" : "provisionalcertificate",
  "deleted" : false,
  "category" : "credential-university",
  "binaryDocuments": [{}]
}
```

***

[Back to Event Data Model list](Data-Models)