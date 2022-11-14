### `ProgramSelection` Data model ###

| Property                           | Type                                                                      |
| ---------------------------------- | ------------------------------------------------------------------------- |
| term                               | [Term](term)                                                              |
| program                            | [Program](program)                                                        |
| ~~preferredCampusCode~~            | _[nullable] string_ (min 1, max 4) (deprecated, use intakeId instead)     |
| ~~preferredIntakeId~~              | _[nullable] string_ Intake selected (deprecated, use intakeId instead)    |
| intakeId                           | _[nullable] string_ Intake selected                                       |
| intakeSisIdentifier                | _[nullable] string_ (min 1, max 100)                                      |
| choiceNumber                       | _number_ (less than 0 = EAP/ESL Program, greater than 0 = Normal Program) |
| futureProgram                      | _[nullable]_ [Program](program)                                           |
| decision                           | _[nullable]_ [ProgramDecision](programdecision)                           |
| collegeSuggestion                  | _boolean_                                                                 |
| hasProgramAdmissionRequirements    | _boolean_                                                                 |
| hasProgramSupplementalRequirements | _boolean_                                                                 |
| majorDescription                   | _[nullable] string_ [ProgramMajor](programmajor)                          |
| masterType                         | _[nullable] string_ [ProgramMasterType](programmastertype)                |
| teachingSubjectDescription         | _[nullable] string_ [ProgramTeachingSubject](programteachingsubject)      |
| teachingSubject2Description        | _[nullable] string_ [ProgramTeachingSubject](programteachingsubject)      |
| trainingSite                       | _[nullable] _string_ ([TrainingSite Lookup](trainingsite))                |

Example: See [ApplicationFull](applicationfull#example)

***

[Back to Event Data Model list](Data-Models)