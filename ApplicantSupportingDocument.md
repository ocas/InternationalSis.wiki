### `ApplicantSupportingDocument` Data model ###

| Property        | Type                                                       |
| --------------- | ---------------------------------------------------------- |
| type            | _string_ (Code from [SupportingDocumentType Lookup](supportingdocumenttype))     |
| category        | _string_ (Category from [SupportingDocumentType Lookup](supportingdocumenttype)) |
| binaryDocuments | Array[1..10] of [BinaryDocument](binarydocument)          |

**_Example:_**

```JSON
{
  "type" : "provisionalcertificate",
  "category" : "credential-university",
  "binaryDocuments": [{}]
}
```

***

[Back to Event Data Model list](Data-Models)