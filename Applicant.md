| Property                  | Type                                                                       |
| ------------------------- | -------------------------------------------------------------------------- |
| id                        | _string_ guid                                                              |
| number                    | _string_ (min 1, max 20) the Applicant Number (not Application Number)     |
| version                   | number (used for historical profile tracking)                              |
| created                   | _string_ ISO 8601 Date Formatted String                                    |
| updated                   | _string_ ISO 8601 Date Formatted String                                    |
| legalName                 | [ApplicantName](applicantname)                                             |
| dateOfBirth               | _string_ date string in format `yyyy-MM-dd`                                |
| canadianStatus            | [CanadianStatus](canadianstatus)                                           |
| primaryCitizenshipCountry | _string_ ISO3166-1 alpha-2 [see mappings](country-and-provinces)           |
| countryOfBirth            | _string_ ISO3166-1 alpha-2 [see mappings](country-and-provinces)           |
| primaryLanguage           | _string_ ISO639-1 alpha-2 [see mappings](languages)                        |
| passportNumber            | _string_ matches regular expression _[0-9A-Z]{1,20}_                       |
| fullLegalName             | _string_ (min 1, max 450)                                                  |
| casualNames               | Array[0..10] of [ApplicantName](applicantname)                             |
| gender                    | _string_ [Gender](gender)                                                  |
| studentId                 | _[nullable] string_                                                        |
| mailingAddress            | [Address](address)                                                         |
| currentAddress            | _[nullable]_ [Address](address)                                            |
| phones                    | Array[1..10] of [Phone](phone)                                             |
| emails                    | Array[1..10] of strings (each email, min 5, max 128)                       |
| emergencyContact          | [EmergencyContact](emergencycontact)                                       |
| credentials               | Array[1..10] of [ApplicantCredential](applicantcredential)                 |
| proficiencies             | Array[0..10] of [ApplicantProficiency](applicantproficiency)               |
| identificationDocuments   | Array[1..10] of [ApplicantSupportingDocument](applicantsupportingdocument) |
| visaDocuments             | Array[0..10] of [ApplicantSupportingDocument](applicantsupportingdocument) |
| otherDocuments            | Array[0..10] of [ApplicantSupportingDocument](applicantsupportingdocument) |
| timestamp                 | _string_ ISO 8601 Date Formatted String                                    |
| by                        | _string_ (min 1, max 255)                                                  |

Example: See [Appendix: ApplicationFull](examples#applicationfull)