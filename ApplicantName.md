### `ApplicantName` Data model ###

| Property    | Type                                                 |
| ----------- | ---------------------------------------------------- |
| firstName   | _string_ (min 0, max 35)                             |
| middleNames | Array[0..10] of _strings_ (each item, min 1, max 20) |
| lastName    | _string_ (min 0, max 35)                             |
| prefix      | _[nullable] string_ ([NamePrefix Lookup](nameprefix))          |
| suffix      | _[nullable] string_ ([NameSuffix Lookup](namesuffix))          |

**_Notes:_**

The applicant must have a firstName or a lastName, but does not need to have both.
So it's possible to get `"firstName": "", "lastName": "Smith"`. This might require
that upon ingestion into your systems, you substitute an empty character, or marker
character which indicates the applicant does not have a first or last name.

**_Example:_**

```JSON
{
  "firstName": "John",
  "middleNames": [],
  "lastName": "O'Keefe",
  "prefix": "mr",
  "suffix": null
}
```

***

[Back to Event Data Model list](Data-Models)