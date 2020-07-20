### `EmergencyContact` Data model ###

| Property          | Type                                       |
| ----------------  | ------------------------------------------ |
| name              | _string_ (min 1, max 100)                  |
| phone             | [Phone](phone)                            |
| email             | _string_ (min 5, max 128)                  |
| relationship      | _string_ (min 1, max 50)                   |
| relationshipCode  | _string_ ([RelationshipType Lookup](relationshiptype))      |
| spokenLanguage    | _string_ ([Languages Lookup](languages)) ISO 6392-1 |

**_Example:_**

```JSON
{
  "name" : "Beth Smith",
  "phone" : {},
  "email" : "beth@example.com",
  "relationship" : "Mother",
  "relationshipCode": "other",
  "spokenLanguage" : "en"
}
```

***

[Back to Event Data Model list](Data-Models)