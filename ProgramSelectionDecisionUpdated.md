### `ProgramSelectionDecisionUpdated` Data model ###

| Property            | Type                                                  |
| ------------------- | ----------------------------------------------------- |
| applicationNumber   | _string_ (min 1, max 20)                              |
| applicationCycle    | _number_ ([ApplicationCycle Lookup](applicationcycle))                |
| intakeId            | _[nullable] string_ Intake selected                   |
| intakeSisIdentifier | _[nullable] string_ (min 1, max 100)                  |
| programCode         | _string_ (min 1, max 10)                              |
| studentId           | _[nullable] string_ (min 1, max 30)                   |
| term                | _string_ ([TermCode Lookup](termcode))                |
| state               | _string_ ([ProgramDecisionState Lookup](programdecisionstate))            |
| declineReasonCode   | _[nullable] string_ ([ProgramDeclineReason Lookup](programdeclinereason)) |
| declineReasonOther  | _[nullable] string_ (min 1, max 100)                  |
| timestamp           | _string_ ISO 8601 Date Formatted String               |
| campusCode          | _string_ (min 1, max 4)                               |
| startDate           | _string_ date string in format `yyyy-MM-dd`           |
| by                  | _string_ (min 1, max 255)                             |

**_Example:_**

```JSON
{
  "applicationNumber" : "X1484934",
  "applicationCycle" : 2017,
  "by" : "John Doe",
  "term" : "spring",
  "state" : "Declined",
  "intakeId": null,
  "intakeSisIdentifier" : null,
  "programCode" : "TST1DG5",
  "studentId" : "CNT100771",
  "declineReasonCode" : "other",
  "declineReasonOther" : "Unspecified",
  "timestamp" : "2017-12-08T17:19:02.3269001Z",
  "campusCode" : "C4",
  "startDate" : "2018-01-01",
}
```

***

[Back to Event Data Model list](Data-Models)