### `NewBinaryDocumentInfo` Data model ###

| Property | Type                            |
| -------- | ------------------------------- |
| data     | _string_ Base 64 encoded string |
| name     | _string_ (min 1, max 255)       |
| mimeType | _string_ (min 1, max 255)       |
| length   | _long_ File size in bytes       |

**_Example:_**

```JSON
{
  "data": "[base 64 encoded string]",
  "name": "filename.jpg",
  "mimeType": "image/jpeg",
  "length": 96041
}
```

***

[Back to Event Data Model list](Data-Models)
