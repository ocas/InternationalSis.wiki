### `ApplicantProficiencySubScore` Data model ###

| Property | Type                              |
| -------- | --------------------------------- |
| type     | _string_ ([TestSubType Lookup](testsubtype)) |
| score    | _string_ (min 1, max 80)          |

**_Example:_**

```JSON
{
  "type": "listening",
  "score": "100",
}
```

***

[Back to Event Data Model list](Data-Models)