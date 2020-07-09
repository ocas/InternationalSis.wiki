### Event Naming Guidelines

The subject and and tense each event is chosen carefully. If you'll notice Inbound events are all past tense with a subject + imperative, and outbound events are composed with an imperative + subject.

Some events come in a pair. For example:
**Create Offer** versus **Offer Created**

The tense compliments the system of origin from the colleges perspective. So if the offer was created in your SIS, you are then commanding IAS to **create the offer**. Otherwise, you are creating the offer in the IAS portal, and then your SIS receives an event from the past (**offer created**). 

### Event Flow Overview

![SIS Event Model](https://github.com/ocas/InternationalSis/raw/master/assets/sis-event-exchange.png)

### Inbound Events

| Key | Data Object Type | Parent Event(s) | Description |
| --- | --- | --- | --- |
| ApplicantProfileUpdated | [Applicant](applicant) | ApplicationScreened or ApplicationSubmitted | Changes to the applicant profile, including Supporting docs and sends to SIS |
| ApplicationScreened | [ApplicationFull](applicationfull) | | College user triggers Final Screening Complete in IAS and sends full application to SIS
| ApplicationSubmitted | [ApplicationFull](applicationfull) | | Application is received in SIS when any user hits "Submit" application in IAS |
| ApplicationUpdated | [Application](application) |
| ApplicationClosed | [ApplicationFull](applicationfull) |
| PreAdmitOfferAccepted | [PreAdmitOfferAccepted](preadmitofferaccepted) |
| OfferAccepted | [OfferAccepted](offeraccepted) |
| OfferCreated | [OfferDetails](offerdetails) |
| OfferDeclined | [OfferDeclined](offerdeclined) |
| OfferUpdated | [OfferDetails](offerdetails) |
| OfferRevoked | [OfferRevoked](offerrevoked) |
| OfferWithdrawn | [OfferWithdrawn](offerwithdrawn) |
| OfferRefundRequested | [OfferRefundRequested](offerrefundrequested) |
| OfferDeferralRequested | [OfferDeferralRequested](offerdeferralrequested) |
| OfferPreRegistered | [OfferPreRegistered](offerpreregistered) |
| ~~ProgramSelectionsUpdated~~ (deprecated) | [Application](application) | ApplicationScreened or ApplicationSubmitted |
| ~~ProgramSelectionDeclined~~ (deprecated) | [ProgramSelectionDeclined](programselectiondeclined) | ApplicationScreened or ApplicationSubmitted |
| ProgramDecisionUpdated | [ProgramSelectionDecisionUpdated](programselectiondecisionupdated) | ApplicationScreened or ApplicationSubmitted |

_*Special Note for Parent Event(s):*_ These two events are dependent on being subscribed
to the parent event. This means you have to be subscribed to at least one of the
parent events. These events also behave slightly different depending on which parent
event you are subscribed to.

E.g. If you are subscribed to the ApplicationScreened, then you will not receive any
ApplicantProfileUpdates or ProgramSelectionUpdates until the application has had
it's screened flag marked. This eliminates unnecessary notifications for events that
you might receive during the screening process.

### Outbound Events

| Key | Data Object Type |
| --- | --- |
| CreateOffer | [NewOfferInfo](newofferinfo) |
| UpdateOffer | [UpdateOffer](updateoffer) |
| DeclineProgramSelection | [DeclineProgramSelection](declineprogramselection) |
| WaitlistProgramSelection | [WaitlistProgramSelection](waitlistprogramselection) |
| UpsertProgramRecommendation | [UpsertProgramRecommendation](upsertProgramRecommendation) |
| PayOffer | [OfferPaymentReceipt](offerpaymentreceipt) |
| AddOfferPaymentReceipt | [OfferPaymentReceipt](offerpaymentreceipt) |
| RevokeOffer | [RevokeOffer](revokeoffer) |
| UpdateApplicantCollegeDetails | [ApplicantCollegeDetails](applicantcollegedetails) |