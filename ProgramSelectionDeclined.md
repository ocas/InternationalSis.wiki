### `Address` Data model ###

## _*DEPRECATED*_

| Property           | Type                                       |
| ------------------ | ------------------------------------------ |
| applicationNumber  | _string_ (min 1, max 20)                   |
| applicationCycle   | _number_ ([Lookup](applicationcycle))     |
| programCode        | _string_ (min 1, max 10)                   |
| term               | _string_ ([Lookup](termcode))             |
| declineReasonCode  | _string_ ([Lookup](programdeclinereason)) |
| declineReasonOther | _[nullable] string_ (min 1, max 100)       |
| timestamp          | _string_ ISO 8601 Date Formatted String    |
| by                 | _string_ (min 1, max 255)                  |

**_Example:_**

```JSON
{
  "applicationNumber" : "X1484934",
  "applicationCycle" : 2017,
  "by" : "John Doe",
  "term" : "spring",
  "programCode" : "TST1DG5",
  "declineReasonCode" : "other",
  "declineReasonOther" : "Unspecified",
  "timestamp" : "2017-12-08T17:19:02.3269001Z"
}
```

***

[Back to Event Data Model list](Data-Models)