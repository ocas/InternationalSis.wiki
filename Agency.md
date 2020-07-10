### `Agency` Data model ###

| Property      | Type                                 |
| ------------- | ------------------------------------ |
| name          | _string_ (min 1, max 255)            |
| sisIdentifier | _[nullable] string_ (min 1, max 100) |
| id            | _string_ guid                        |

**_Example:_**

```JSON
{
  "name": "Agency Test",
  "sisIdentifier": "ABC123",
  "id": "083d06b1-4224-4003-919a-fd9fedff428a"
}
```

***

[Back to Event Data Model list](Data-Models)