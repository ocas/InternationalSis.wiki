### `DeclineProgramSelection` Data model ###

| Property           | Type                                                                                                           |
| ------------------ | -------------------------------------------------------------------------------------------------------------- |
| applicationNumber  | _string_ (min 1, max 20)                                                                                       |
| applicationCycle   | _number_ ([ApplicationCycle Lookup](applicationcycle)) _[nullable]_ if intakeId or intakeSisIdentifier is provided             |
| programCode        | _string_ (min 1, max 10) _[nullable]_ if intakeId or intakeSisIdentifier is provided                           |
| term               | _string_ ([TermCode Lookup](termcode)) _[nullable]_ if intakeId or intakeSisIdentifier is provided                     |
| intakeId           | _[nullable] string_ guid, if provided, then intakeSisIdentifier-applicationCycle-programCode-term must be null |
| intakeSisIdentifier| _[nullable] string_ (min 1, max 100) if provided, then intakeId-applicationCycle-programCode-term must be null |
| declineReasonCode  | _string_ ([ProgramDeclineReason Lookup](programdeclinereason))                                                                     |
| declineReasonOther | _[nullable] string_ (min 1, max 100)                                                                           |
| sendNotification   | _boolean_ _[nullable]_ if provided, then it sends notification base in flag. Default is true.   		          |

**_Example:_**

```JSON
{
  "applicationNumber" : "X1484934",
  "applicationCycle" : 2017,
  "programCode" : "TST1DG5",
  "term" : "spring",
  "intakeId" : null,
  "intakeSisIdentifier" : null,
  "declineReasonCode" : "admissionrequirement",
  "sendNotification" : true
}
```

***

[Back to Event Data Model list](Data-Models)