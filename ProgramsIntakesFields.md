### `ProgramsIntakesFields` Data model ###

## Program Fields

The full list of Program fields is documented here:
https://github.com/ocas/InternationalSis/wiki/ProgramFull

| Fields                    | Required | Description                                                                                                                                                                                                    | Type/Format |
|---------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| Title                     | Yes      | Name/title of the Program                                                                                                                                                                                      | String          |
| Code                      | Yes      | Unique code used to identify the Program                                                                                                                                                                       | String          |
| ProgramType              | Yes      | International program type of program which is one of: NORMAL, EAP, or ESL                                                                                                                                     | String          |
| MinistryCode \(MCU\)     | No       | Ministry approved 5 digit code of the program                                                                                                                                                                  | String          |
| MinistryCode \(CCDO\)    | No       | Ministry approved 5 digit code of the program                                                                                                                                                                  | String          |
| APS Number                | No       | APS number assigned to the program                                                                                                                                                                             | String          |
| Credential                | Yes      | Credential type of the program which is one of: Degree, Ontario College Advanced Diploma, Ontario College Certificate, Ontario College Diploma, Ontario College Graduate Certificate \(Post\-Graduate\), Other | String          |
| PracticalExperience      | Yes      | Internship type of the program which is one of: Not Available, Co\-op Optional, Co\-op Required, Field Placement Required, Unpaid Field Placement Required, Industry Placement Required, Internship Required   | String          |
| InternshipFieldofWork  | No       | eg\. if program is Business\-Accounting, then field of work could be "Chartered Accountant"                                                                                                                    | String          |
| ExchangeProgram          | Yes      | Is the program an Exchange Program, Yes or No                                                                                                                                                                  | TRUE            |
| HighlyCompetitive        | Yes      | Is the program Highly Competitive, Yes or No                                                                                                                                                                   | TRUE            |
| AllowFutureProgram      | Yes      | Allow future program selections, Yes or No                                                                                                                                                                     | TRUE            |
| AvailableFuturePrograms | Yes      | All or list                                                                                                                                                                                                    |
| Admission Requirements Url | No      | URL for Admission  Requirements                                                                                                                                                                         | String                  |
| Admission Requirements Content | No      | Content for Admission  Requirements                                                                                                                                                                         | String                   |
| Supplemental Admission Requirements | No      | Does this program have Supplemental Requirements,   Yes or No                                                                                                                                                                                   | FALSE         |
| Level of Study            | No | Identify the level of study from ([LevelOfStudyType Lookup](levelofstudytype))  |
| Program Category          | No | Identify the Program Category from ([ProgramCategoryType Lookup](programcategorytype)) |

**_Notes:_**

A program can only be deleted when there are no intakes linked to that program.

The following fields cannot be modified once the program has been created. Please contact OCAS for more details.

* Program type
* Credential

## Intake Fields

The full list of Intake fields is documented here:
https://github.com/ocas/InternationalSis/wiki/IntakeFull

| Fields                              | Required | Description                                                                                                                                                                                                                       | Type/Format |
|-------------------------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| Program                             | Yes      | The parent program for the intake                                                                                                                                                                                                 |
| CampusName                         | Yes      | Name of the Campus where the program is available                                                                                                                                                                                 |
| Length                              | Yes      | Length/duration of the program with respect to Unit of measure \(next field\)                                                                                                                                                     |
| LengthUnitsofMeasure             | Yes      | Unit of measure of the program which is one of: Academic Year\(s\) \(Periods Of 8 Months\), Half\-Semester\(s\), Month\(s\), Semester\(s\), Semester\(s\) \(Consecutive\), Unknown, Week\(s\), Year\(s\) \(Periods Of 12 Months\) |
| ApplicationCycle                   | No       | OCAS Application cycle                                                                                                                                                                                                            |
| Term                                | No       | Term \(Fall, Winter, or Spring\) from within the selected cycle; eg\. Fall 2019                                                                                                                                                   |
| StartDate                          | Yes      | Actual day the intake starts                                                                                                                                                                                                      | yyyy\-mm\-dd    |
| Availability                        | Yes      | Availability of the intake which is one of, Open, or Closed, or Waitlisted                                                                                                                                                        |
| Delivery                            | Yes      | How the program is delivered which is one of, Full\-Time or Part\-Time                                                                                                                                                            |
| SISIntakeIdentifier               | No       | A unique identifier per intake used for SIS data transfer                                                                                                                                                                         |
| EnrollmentMaximum                  | Yes      | Number of INTERNATIONAL seats allotted for the program                                                                                                                                                                            |
| LengthofInternship \(hours\)      | No       | Length of internship                                                                                                                                                                                                              |
| HoursofInstruction \(hours/week\) | No       | Hours the program will be run                                                                                                                                                                                                     |
| NumberofWorkTerms                | No       | Number of Work Terms                                                                                                                                                                                                              |
| ExpirationofLetterofAcceptance  | No       | Final day the offer confirmation made by applicants will be accepted                                                                                                                                                              | yyyy\-mm\-dd    |
| ApproximateProgramCompletionDate | No       | Actual day the intake ends                                                                                                                                                                                                        | yyyy\-mm\-dd    |
| IntakeEntryLevels                 | Yes      | Comma separated list of valid entry levels: \(Level 1, Level 2, Level 3, Advanced, Degree Completion\)                                                                                                                            |
| FirstDepositAmount                | No       | Minimum first deposit payment acceptable from applicant                                                                                                                                                                           |
| FirstDepositDueDate              | No       | Final date to make the first deposit payment                                                                                                                                                                                      | yyyy\-mm\-dd    |
| SecondDepositAmount               | No       | Minimum second deposit payment acceptable from applicant                                                                                                                                                                          |
| SecondDepositDueDate             | No       | Final date to make the second deposit payment                                                                                                                                                                                     | yyyy\-mm\-dd    |
| ThirdDepositAmount                | No       | Minimum third deposit payment acceptable from applicant                                                                                                                                                                           |
| ThirdDepositDueDate              | No       | Final date to make the third deposit payment                                                                                                                                                                                      | yyyy\-mm\-dd    |
| FourthDepositAmount               | No       | Minimum fourth deposit payment acceptable from applicant                                                                                                                                                                          |
| FourthDepositDueDate             | No       | Final date to make the fourth deposit payment                                                                                                                                                                                     | yyyy\-mm\-dd    |
| FirstTuitionPaymentAmount        | No       | Minimum first tuition payment acceptable from applicant                                                                                                                                                                           |
| FirstTuitionPaymentDueDate      | No       | Final date to make the first tuition payment                                                                                                                                                                                      | yyyy\-mm\-dd    |
| SecondTuitionPaymentAmount       | No       | Minimum second tuition payment acceptable from applicant                                                                                                                                                                          |
| SecondTuitionPaymentDueDate     | No       | Final date to make the second tuiton payment                                                                                                                                                                                      | yyyy\-mm\-dd    |
| ThirdTuitionPaymentAmount        | No       | Minimum third tuition payment acceptable from applicant                                                                                                                                                                           |
| ThirdTuitionPaymentDueDate      | No       | Final date to make the third tuition payment                                                                                                                                                                                      | yyyy\-mm\-dd    |
| FourthTuitionPaymentAmount       | No       | Minimum fourth tuition payment acceptable from applicant                                                                                                                                                                          |
| FourthTuitionPaymentDueDate     | No       | Final date to make the fourth tuition payment                                                                                                                                                                                     | yyyy\-mm\-dd    |
| TuitionFees                        | No       | Total tuition fees for the program                                                                                                                                                                                                |
| MandatoryAncillaryFees            | No       | Any ancillary fees for the program                                                                                                                                                                                                |
| Additional Fee One | No | Any ancillary fees for the program |
| Additional Fee Two | No | Any ancillary fees for the program |
| Additional Fee Three | No | Any ancillary fees for the program |
| Additional Fee Four | No | Any ancillary fees for the program |
| Additional Fee Five | No | Any ancillary fees for the program |
| Arrival Date | No | Arrival Date | yyyy\-mm\-dd    |
| Last Registration Date | No | Last Registration Date | yyyy\-mm\-dd    |
| Approximate Program Length | No | Approximate Program Length in years | 



**_Notes:_**

An intake cannot be deleted when there is at least one application tied to that intake.

The following fields cannot be modified after the Intake is created. Please contact OCAS for more details.

* Program
* Campus Name
* Length
* Length Units of Measure
* Application Cycle
* Term
* Start Date
* Availability
* Delivery
* SIS Intake Identifier

***

[Back to Event Data Model list](Data-Models)