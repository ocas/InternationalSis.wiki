### Error and Warning Codes ###

#### Error Codes ####

Below is a table of error codes that may be returned from the SIS API

| Code   | Description                               |
| ------ | ----------------------------------------- |
| 404.13 | Request content size too large            |
| E0001  | Unknown Middleware Exception              |
| E0030  | Not Found Error                           |
| E0050  | Unauthorized Error                        | 
| E0056  | Invalid Feature Configuration             |
| E0070  | Error In State Machine                    |
| E0071  | Invalid state transition                  |
| E0080  | Invalid Term Code                         |
| E0081  | Invalid Program Code                      |
| E0082  | Invalid Campus Code                       |
| E0083  | Invalid Delivery Option Code              |
| E0084  | Invalid Application Cycle                 |
| E0086  | Duplicate Event Id Race Condition         |
| E0085  | Duplicate Event Id With Different Payload |
| E0090  | Ack Out of Order                          |
| E0091  | Invalid Offer State Transition            |

#### Warning Codes ####

Below is a table of warning codes that may be returned from the SIS API

| Code  | Description                                                                     |
| ----- | ------------------------------------------------------------------------------- |
| W0010 | Duplicate Event Id and Payload Sent to API                                      |
| W0110 | Attempt to Pay Offer In Revoked, Declined, or Withdrawn State                   |
| W0120 | Cannot revoke an offer that is already in Revoked, Declined, or Withdrawn State |
| W0140 | Create Offer detected multiple applicants with the same student Id              |
| W0150 | Update Offer detected multiple applicants with the same student Id              |
| W0160 | Update Applicant Details detected multiple applicants with the same student Id  |