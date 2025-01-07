The following is a complete list of all lookups defined in models used by Events. This is for reference only. For context of when each lookup type is used, see [Data Models](data-models).

# Database Exports Documentation Has Moved

This documentation is deprecated. All database exports documentation has been migrated to the following locations:

- ~~[ApplicationCycle](https://github.com/ocas/InternationalSis/blob/master/lookups/lookups.md)~~ [ApplicationCycle](https://developer.ocas.ca/international-sis/docs/sis-event-data/lookups#applicationcycle)
- ~~[Country and Provinces (includes PSIS)](https://github.com/ocas/InternationalSis/blob/master/lookups/lookups.md)~~ [Country and Province](https://developer.ocas.ca/international-sis/docs/sis-event-data/lookups#country-and-province)
- ~~[Languages (includes PSIS)](https://github.com/ocas/InternationalSis/blob/master/lookups/lookups.md)~~ [Languages](https://developer.ocas.ca/international-sis/docs/sis-event-data/lookups#languages)

### Static Lookups ###

*contains model state diagrams 

- [ApplicantTypes](ApplicantType)
- [ApplicationAssessmentStatus](ApplicationAssessmentStatus)
- [ApplicationAssessmentTestCodeStatus](ApplicationAssessmentTestCodeStatus)
- [ApplicationEnglishProficiency](ApplicationEnglishProficiency)
- [ApplicationStates](ApplicationStates)*
- [CanadianStatus](CanadianStatus)
- [BasisOfAdmissionReason](BasisOfAdmissionReason)
- [EducationAssessmentIntakeType](EducationAssessmentIntakeType)
- [EducationCredentialStatus](EducationCredentialStatus)
- [EducationCredentialType](EducationCredentialType)
- [EffectiveIntakeAvailabilityStatus](EffectiveIntakeAvailabilityStatus)
- [EntryLevelType](EntryLevelType)
- [FutureProgramType](FutureProgramType)
- [Gender](Gender)
- [GradeSourceType](GradeSourceType)
- [IntakeAvailabilityStatus](IntakeAvailabilityStatus)
- [IntakeDeliveryOption](IntakeDeliveryOption)
- [IntakeDeliveryType](IntakeDeliveryType)
- [IntakeLengthType](IntakeLengthType)
- [InternationalProgramType](InternationalProgramType)
- [InternshipType](InternshipType)
- [LevelAchievedType](LevelAchievedType)
- [levelOfCompletenessCollegeType](levelOfCompletenessCollegeType)
- [LevelOfCompletenessPostDegreePostDiplomaType](LevelOfCompletenessPostDegreePostDiplomaType)
- [LevelOfCompletenessPostSecondaryUniversityType](LevelOfCompletenessPostSecondaryUniversityType)
- [LevelOfCompletenessSecondaryType](LevelOfCompletenessSecondaryType)
- [LevelOfStudyType](LevelOfStudyType)
- [NamePrefix](NamePrefix)
- [NameSuffix](NameSuffix)
- [OfferConditionType](OfferConditionType)
- [OfferDeclineReasons](offerdeclinereasons)
- [OfferDeferralState](OfferDeferralState)
- [OfferRefundState](OfferRefundState)
- [OfferRevokeType](OfferRevokeType)
- [OfferState](OfferState)*
- [PhoneType](PhoneType)
- [ProgramCategoryType](ProgramCategoryType)
- [ProgramCredentialType](ProgramCredentialType)
- [ProgramDecisionState](ProgramDecisionState)*
- [ProgramDeclineReason](ProgramDeclineReason)
- [ProgramLengthType](ProgramLengthType)
- [ProgramMajor](ProgramMajor)
- [ProgramMasterType](ProgramMasterType)
- [ProgramRecommendationReason](ProgramRecommendationReason)
- [ProgramTeachingSubject](ProgramTeachingSubject)
- [ReceiptType](ReceiptType)
- [RuleApplicableTo](RuleApplicableTo)
- [SchoolType](SchoolType)
- [ScreeningStatus](ScreeningStatus)
- [SupportingDocumentType](SupportingDocumentType)
- [TermCode](TermCode)
- [TestSubType](TestSubType)
- [TestType](TestType)
- [WithdrawType](WithdrawType)

### Lookups Nugget Package ###
We have added to the [nuget package](nuget-packages) for all the lookups listed above for anyone developing in .NET.
Here is an example of the EducationCredentialType class which contains different types of credentials, you can set the credential by calling directly the static class with the property.

`EducationCredentialType.SecondaryDiploma`

***

 [<< &nbsp;Event Data Models](Data-Models) &nbsp;&nbsp;| &nbsp;&nbsp;[Frequently Asked Questions &nbsp;>>](faq)