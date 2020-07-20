### `Term` Data model ###

| Property         | Type                                        |
| ---------------- | ------------------------------------------- |
| applicationCycle | _number_ ([ApplicationCycle Lookup](applicationcycle))       |
| code             | _string_ ([TermCode Lookup](termcode))               |
| startDate        | _string_ date string in format `yyyy-MM-dd` |
| endDate          | _string_ date string in format `yyyy-MM-dd` |

**_Example:_**

```JSON
{
  "applicationCycle":2019,
  "code":"fall",
  "startDate":"2019-08-01",
  "endDate":"2019-11-30"
}
```

***

[Back to Event Data Model list](Data-Models)