### `BinaryDocument` Data model ###

| Property   | Type                                    |
| ---------- | --------------------------------------- |
| id         | _string_ guid                           |
| deleted    | _boolean_                               |
| link       | _string_ Base 64 encoded string         |
| name       | _string_ (min 1, max 255)               |
| mimeType   | _string_ (min 1, max 255)               |
| uploaded   | _string_ ISO 8601 Date Formatted String |
| uploadedBy | _string_ identity server name of user   |

**_Example:_**

```JSON
{
  "id": "00000000-0000-0000-0000-000000000000",
  "deleted": false,
  "link": "https://someurltodownloadfile",
  "name": "filename.jpg",
  "mimeType": "image/jpeg",
  "uploaded": "2017-12-08T17:19:02.3269001Z",
  "uploadedBy": "Jane Smith"
}
```

***

[Back to Event Data Model list](Data-Models)