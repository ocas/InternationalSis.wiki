### `ProgramDecision` Data model ###

| Property            | Type                                                                      |
| ------------------- | ------------------------------------------------------------------------- |
| state               | _string_ ([ProgramDecisionState Lookup](programdecisionstate))                                |
| declineReasonCode   | _[nullable] string_ ([ProgramDeclineReason Lookup](programdeclinereason))                     |
| declineReasonOther  | _[nullable] string_ (min 1, max 100)                                      |

Example: See [ApplicationFull](applicationfull#example)

***

[Back to Event Data Model list](Data-Models)


