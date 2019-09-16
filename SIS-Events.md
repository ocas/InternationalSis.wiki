### Inbound Events

| Key                                       | Data Object Type                                                   | Parent Event(s)                             |
| ----------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------- |
| ApplicantProfileUpdated                   | [Applicant](applicant)                                             | ApplicationScreened or ApplicationSubmitted |
| ApplicationScreened                       | [ApplicationFull](applicationfull)                                 |                                             |
| ApplicationSubmitted                      | [ApplicationFull](applicationfull)                                 |                                             |
| ApplicationUpdated                        | [Application](application)                                         |                                             |
| ApplicationClosed                         | [ApplicationFull](applicationfull)                                 |                                             |
| PreAdmitOfferAccepted                     | [PreAdmitOfferAccepted](preadmitofferaccepted)                     |                                             |
| OfferAccepted                             | [OfferAccepted](offeraccepted)                                     |                                             |
| OfferCreated                              | [OfferDetails](offerdetails)                                       |                                             |
| OfferDeclined                             | [OfferDeclined](offerdeclined)                                     |                                             |
| OfferUpdated                              | [OfferDetails](#offerdetails)                                       |                                             |
| OfferRevoked                              | [OfferRevoked](offerrevoked)                                       |                                             |
| OfferWithdrawn                            | [OfferWithdrawn](offerwithdrawn)                                   |                                             |
| OfferPreRegistered                        | [OfferPreRegistered](offerpreregistered)                           |                                             |
| ~~ProgramSelectionsUpdated~~ (deprecated) | [Application](application)                                         | ApplicationScreened or ApplicationSubmitted |
| ~~ProgramSelectionDeclined~~ (deprecated) | [ProgramSelectionDeclined](programselectiondeclined)               | ApplicationScreened or ApplicationSubmitted |
| ProgramDecisionUpdated                    | [ProgramSelectionDecisionUpdated](programselectiondecisionupdated) | ApplicationScreened or ApplicationSubmitted |

_*Special Note for Parent Event(s):*_ These two events are dependent on being subscribed
to the parent event. This means you have to be subscribed to at least one of the
parent events. These events also behave slightly different depending on which parent
event you are subscribed to.

E.g. If you are subscribed to the ApplicationScreened, then you will not receive any
ApplicantProfileUpdates or ProgramSelectionUpdates until the application has had
it's screened flag marked. This eliminates unnecessary notifications for events that
you might receive during the screening process.

### Outbound Events

| Key                           | Data Object Type                                     |
| ----------------------------- | -----------------------------------------------------|
| CreateOffer                   | [NewOfferInfo](newofferinfo)                         |
| UpdateOffer                   | [UpdateOffer](updateoffer)                           |
| DeclineProgramSelection       | [DeclineProgramSelection](declineprogramselection)   |
| WaitlistProgramSelection      | [WaitlistProgramSelection](waitlistprogramselection) |
| PayOffer                      | [OfferPaymentReceipt](offerpaymentreceipt)           |
| AddOfferPaymentReceipt        | [OfferPaymentReceipt](offerpaymentreceipt)           |
| RevokeOffer                   | [RevokeOffer](revokeoffer)                           |
| UpdateApplicantCollegeDetails | [ApplicantCollegeDetails](applicantcollegedetails)   |