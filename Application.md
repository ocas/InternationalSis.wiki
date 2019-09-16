| Property                      | Type                                                    |
| ----------------------------- | ------------------------------------------------------- |
| id                            | _string_ guid                                           |
| number                        | _string_ (min 1, max 20) the Application Number         |
| agency                        | [Agency](agency)                                       |
| referrals                     | [Referrals](referrals)                                 |
| created                       | _string_ ISO 8601 Date Formatted String                 |
| updated                       | _string_ ISO 8601 Date Formatted String                 |
| submitted                     | _string_ ISO 8601 Date Formatted String                 |
| screeningStatus               | _string_      ([Lookup](screeningStatus))              |
| screened                      | _[nullable] string_ ISO 8601 Date Formatted String      |
| selections                    | Array of [ProgramSelection](programselection)          |
| timestamp                     | _string_ ISO 8601 Date Formatted String                 |
| by                            | _string_ (min 1, max 255)                               |
| applicationEnglishProficiency | _string_     ([Lookup](applicationEnglishProficiency)) |
| applicationUrl                | _string_                                                |

Example: See [Appendix: Application](examples#application)