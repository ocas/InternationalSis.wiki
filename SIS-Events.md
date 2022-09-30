Applicant and admissions data are exchanged using Events which must adhere to certain data type requirements.  Some Event types are Outbound (sent from SIS to IAS and some are Inbound (sent from IAS to SIS).  The following diagram shows each of the event types classified as Inbound or Outbound and reflects which process area they fall under.

### Event Flow Overview

![SIS Event Model](https://github.com/ocas/InternationalSis/raw/master/assets/sis-event-exchange.png)

### Event Naming

The subject and and tense each event is chosen carefully. You will notice Inbound Events are all past tense with a subject + adjective, and Outbound Events are composed with an imperative + subject.

Some events come in a pair. For example:
**Create Offer** versus **Offer Created**

The tense reflects the system of origin from the colleges perspective. So if an offer is created in your SIS, you are then commanding IAS to **create the offer**. Otherwise, you are creating the offer in the IAS portal, and then your SIS receives an Event from the past (**offer created**). 

### Event Subscription ###

In order to receive particular events, IAS must be configured to subscribe those events for your college.  OCAS does this on your behalf, so you will need to identify to OCAS which events you plan to use and request the configuration.  You can choose to subscribe to all events up front or only subscribe as needed through your development process.

### Parent Events ###

Some events are dependent on being subscribed to one of its parent events. This means you have to be subscribed to at least one of the
parent events for the event in question to allow the event to be triggered. These events also behave slightly different depending on which parent
event you are subscribed to.  E.g.: If you are subscribed to the `ApplicationScreened`, then you will not receive any
`ApplicantProfileUpdated` or `ProgramSelectionsUpdated` events until the application has had
it's screened flag marked. This eliminates unnecessary notifications for events that
you might receive during the screening process.

### Application Review Events ###

| Key | Direction | Data Model | Description |
| --- | --- | --- | --- |
| `ApplicationScreened` | Inbound | [ApplicationFull](applicationfull) | College user triggers Final Screening Complete in IAS and sends full application to SIS
| `ApplicationSubmitted` | Inbound | [ApplicationFull](applicationfull) | Application is received in SIS when any user hits "Submit" application in IAS 

### Application Updates Events ###

| Key | Direction | Data Model | Description |
| --- | --- | --- | --- |
| `ApplicationUpdated` | Inbound | [ApplicationFull](applicationfull) | Agent/applicant makes changes to their program selections (when allowed) and send updates to SIS. <br/><br/>College user makes changes to Agency or Referral in IAS and sends updates to SIS
| `ApplicantProfileUpdated` | Inbound | [Applicant](applicant) | Changes to the applicant profile, including Supporting docs and sends to SIS <br/><br/>_Parent Events:_ `ApplicationScreened` or `ApplicationSubmitted`
| `ApplicationClosed` | Inbound | [ApplicationFull](applicationfull) | Close the application in IAS, provide Decision for each program selection and sends to SIS
| `UpdateApplicantCollegeDetails` | Outbound | [ApplicantCollegeDetails](applicantcollegedetails) | Sends Student ID from SIS to IAS

### Admissions Decisions Events ###

| Key | Direction | Data Model | Description |
| --- | --- | --- | --- |
| `ProgramDecisionUpdated` | Inbound | [ProgramSelectionDecisionUpdated](programselectiondecisionupdated) | After final screening is complete, college updates a decision on a program selection (Decline or Waitlist) in IAS and sends to SIS.<br/><br/>NOTE:<br/>If college has SIS Outbound `DeclineProgramSelection `Event enabled, then Decline in IAS will not be possible. <br/><br/>If college has SIS Outbound `WaitlistProgramSelection `Event is enabled, then Waitlist in the IAS will not be possible.<br/><br/>_Parent Events:_ `ApplicationScreened` or `ApplicationSubmitted` |
| `DeclineProgramSelection` | Outbound | [DeclineProgramSelection](declineprogramselection) | College user Declines Program Selection in SIS and sends status "Declined" to IAS
| `WaitlistProgramSelection` | Outbound | [WaitlistProgramSelection](waitlistprogramselection) | College waitlists the program selection in SIS and sends Waitlist status to IAS
| `UpsertProgramRecommendation` | Outbound | [NewProgramRecommendation](newprogramrecommendation) | The college wants to recommend a different program because the applicant cannot be admitted to the requested program 
| ~~`ProgramSelectionsUpdated`~~ (deprecated) | Inbound | [Application](application) | _Parent Events:_ `ApplicationScreened` or `ApplicationSubmitted` |
| ~~`ProgramSelectionDeclined`~~ (deprecated) | Inbound | [ProgramSelectionDeclined](programselectiondeclined) | _Parent Events:_ `ApplicationScreened` or `ApplicationSubmitted` |

### Offer Decisions Events ###

| Key | Direction | Data Model | Description |
| --- | --- | --- | --- |
| `OfferCreated` | Inbound | [OfferDetails](offerdetails) | Creates Offer in IAS College Portal and sends offer details to SIS
| `OfferUpdated` | Inbound | [OfferDetails](offerdetails) | Re-issue offer in IAS and sends updated offer details to SIS
| `OfferRevoked` | Inbound | [OfferRevoked](offerrevoked) | Revokes Offer in IAS and sends updated offer state to SIS
| `OfferAccepted` | Inbound | [OfferAccepted](offeraccepted) | Applicant/Agent accepts offer in IAS
| `OfferDeclined` | Inbound | [OfferDeclined](offerdeclined) | Applicant/Agent declines offer in IAS
| `OfferWithdrawn` | Inbound | [OfferWithdrawn](offerwithdrawn) | Agent/applicant withdraws acceptance to an offer in IAS and sends withdrawn state to SIS. <br/><br/>NOTE: Withdraw Acceptance can occur after Paid status and after Pre-Registered status
| `PreAdmitOfferAccepted` | Inbound | [PreAdmitOfferAccepted](preadmitofferaccepted) | Agent/applicant accepts a Pre-Admit and sends status to SIS
| `CreateOffer` | Outbound | [NewOfferInfo](newofferinfo) | College creates offer in SIS and sends Offer details (and offered state) to IAS
| `UpdateOffer` | Outbound | [UpdateOffer](updateoffer) | College user reissues Offer in SIS and sends updated Offer data to IAS
| `RevokeOffer` | Outbound | [RevokeOffer](revokeoffer) | College user revokes Offer in SIS and sends status update to IAS
| `PayOffer` | Outbound | [OfferPaymentReceipt](offerpaymentreceipt) | College indicates payment received in SIS and sends "Paid" offer status to IAS along with payment details for generating the payment receipt
| `AddOfferPaymentReceipt` | Outbound | [OfferPaymentReceipt](offerpaymentreceipt) | College tracks new payment in SIS and sends updated payment receipts to the IAS 
| `UpdateOfferDeferralState` | Outbound | [UpdateOfferDeferralState](UpdateOfferDeferralState) | College can change Deferral state and send an email to the applicant and agent

### Post Confirmation Actions Events ###

| Key | Direction | Data Model | Description |
| --- | --- | --- | --- |
| `OfferRefundRequested` | Inbound | [OfferRefundRequested](offerrefundrequested) | When any user selects triggers "Refund Requested" offer state in IAS
| `OfferDeferralRequested` | Inbound | [OfferDeferralRequested](offerdeferralrequested) | When any user selects triggers "Deferral Requested" offer state in IAS, this happens when Deferral is updated as well. 
| `OfferPreRegistered` | Inbound | [OfferPreRegistered](offerpreregistered) | Agent/applicant indicates Visa Received in IAS, offer state changes to Pre-Registered and sends to SIS
| `OfferDeferralUpdated` | Inbound | [OfferDeferralUpdated](offerDeferralUpdated) | College can change Offer Deferral states - Approve/Deny/InProgress, and sends to SIS
| `OfferRefundUpdated` | Inbound | [OfferRefundUpdated](offerRefundUpdated) | College can change Offer Refund states - Approve/Deny/InProgress, and sends to SIS
***

 [<< &nbsp;Getting Started](getting-started) &nbsp;&nbsp;| &nbsp;&nbsp;[Synchronizing State &nbsp;>>](Synchronizing-State)