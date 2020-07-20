### `ScreeningStatusHistory` Data model ###

| Property     | Type                                    |
| ------------ | --------------------------------------- |
| status       | _string_ [ScreeningStatus Lookup](ScreeningStatus)               |
| timestamp    | _string_ ISO 8601 Date Formatted String |     
| by           | _string_ (min 1, max 255)               |

**_Example:_**

```JSON
{
    "status": "InitialScreeningComplete",
    "timestamp" : "2017-12-08T17:19:02.3269001Z",
    "by" : "John Doe",
}
```

***

[Back to Event Data Model list](Data-Models)
