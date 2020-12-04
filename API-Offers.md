| Method | Related Sis Event                                     | Relative Path                                                             |
| ------ | ----------------------------------------------------- | ------------------------------------------------------------------------- |
| GET    | N/A                                                   | [/api/v1/offers](#get-apiv1offers)                                        |
| POST   | *[CreateOffer](sis-events#outbound-events)            | [/api/v1/offers](#post-apiv1offers)                                       |
| PUT    | *[UpdateOffer](sis-events#outbound-events)            | [/api/v1/offers](#put-apiv1offers)                                        |
| PUT    | *[PayOffer](sis-events#outbound-events)               | [/api/v1/offers/pay](#put-apiv1offerspay)                                 |
| PUT    | *[AddOfferPaymentReceipt](sis-events#outbound-events) | [/api/v1/offers/add-payment-receipt](#put-apiv1offersadd-payment-receipt) |
| PUT    | *[RevokeOffer](sis-events#outbound-events)            | [/api/v1/offers/revoke](#put-apiv1offersrevoke)                           |
| PUT    | *[UpdateOfferDeferralState](sis-events#outbound-events) | [/api/v1/offers/update-deferral](#put-apiv1offersupdatedeferral)        |

_*Note: these endpoints can optionally provide a [X-Correlation-Id](sis-api#x-correlation-id-header) header_

#### GET /api/v1/offers ####

_Query Params:_  
applicationNumber  
intakeSisIdentifier

Response: see [OfferDetails](OfferDetails)

#### POST /api/v1/offers ####

Request Body: see [NewOfferInfo](newofferinfo)  
Response: see [OfferDetails](OfferDetails)

Response Body: see [OfferDetails](offerdetails)

#### PUT /api/v1/offers ####

Request Body: see [UpdateOffer](updateoffer)  
Response: see [OfferDetails](OfferDetails)

Response Body: see [OfferDetails](offerdetails)

#### PUT /api/v1/offers/pay ####

Request Body: see [OfferPaymentReceipt](offerpaymentreceipt)  
Response: see [OfferDetails](OfferDetails)

Response Body: see [OfferDetails](offerdetails)

#### PUT /api/v1/offers/add-payment-receipt ####

Request Body: see [OfferPaymentReceipt](offerpaymentreceipt)  
Response: see [OfferDetails](OfferDetails)

Response Body: see [OfferDetails](offerdetails)

#### PUT /api/v1/offers/revoke ####

Request Body: see [RevokeOffer](revokeoffer)

Response Body: see [OfferDetails](offerdetails)

#### PUT /api/v1/offers/update-deferral ####

Request Body: see [UpdateOfferDeferralState](updateofferdeferralstate)

Response Body: see [OfferDetails](offerdetails)
