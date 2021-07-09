### `ApplicationAssessmentTestCode ` Data model ###

| Property       | Type                                                       |
| -------------- | ---------------------------------------------------------- |
| testCode       | _string_ (min 1, max 50)                                   |
| subTestCode    | _string_ (min 1, max 50)                                   |
| description    | _string_ (min 1, max 255)                                  |
| evaluationDate | _string_ date string in format yyyy-MM-dd                  |
| status         | _string_ ([ApplicationAssessmentTestCodeStatus Lookup](ApplicationAssessmentTestCodeStatus)) |
| value          | _[nullable] string_ (required only when status = Complete) |
| created        | _string_ ISO 8601 Date Formatted String                    |
| updated        | _string_ ISO 8601 Date Formatted String                    |
| by             | _string_ (min 1, max 255)                                  |

**_Example:_**

```JSON
{
  "testCode": "BAO",
  "subTestCode": "123",
  "description": "description",
  "evaluationDate": "2021-06-04",
  "status": "Complete",
  "value": "23",
  "created": "2017-12-08T17:19:02.3269001Z",
  "updated": "2017-12-10T11:19:46.6378594Z",
  "by": "Esperanza Abe Lexus Jeromy Edmond Kristian Alan Henry Medhurst",
}
```

***

[Back to Event Data Model list](Data-Models)