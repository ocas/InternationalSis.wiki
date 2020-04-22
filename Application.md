| Property                      | Type                                                    |
| ----------------------------- | ------------------------------------------------------- |
| id                            | _string_ guid                                           |
| number                        | _string_ (min 1, max 20) the Application Number         |
| state                         | _string_ ([Lookup](applicationstates))                  |
| agency                        | [Agency](agency)                                        |
| referrals                     | [Referrals](referrals)                                  |
| created                       | _string_ ISO 8601 Date Formatted String                 |
| updated                       | _string_ ISO 8601 Date Formatted String                 |
| submitted                     | _string_ ISO 8601 Date Formatted String                 |
| screeningStatus               | _string_      ([Lookup](screeningstatus))               |
| screened                      | _[nullable] string_ ISO 8601 Date Formatted String      |
| selections                    | Array of [ProgramSelection](programselection)           |
| timestamp                     | _string_ ISO 8601 Date Formatted String                 |
| by                            | _string_ (min 1, max 255)                               |
| applicationEnglishProficiency | _string_     ([Lookup](applicationenglishproficiency))  |
| applicationUrl                | _string_                                                        |
| declaredStudentId             | _[nullable] string_                                             |
| declaredEmail                 | _[nullable] string_                                             |
| screeningHistory              | Array[0..N] of [ScreeningStatusHistory](screeningstatushistory) |
| programRecommendations        | Array[0..N] of [ProgramRecommendation](programrecommendation) |

### Selections ###

The program selections array after submission will only ever be added on (if there is room). We never delete or modify the program selections on an application that has been submitted.

**Example:** See [Appendix: Application](examples#application)