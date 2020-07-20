IAS SIS integration is a modern, event-based messaging solution that at its core provides a secure, Web API to facilitate two-way communication.  As an alternative to accessing the IAS API directly, OCAS has built windows services (Sender/Receiver clients) that can be used to push and pull Event data to a local staging database.  

<em>OCAS recommends leveraging the IAS API directly to get the most out of the IAS integration capabilities. </em>

Depending on your college's technology stack and development team you may have a preference integration approach taken.  For teams familiar with writing code to invoke APIs, direct communication with the IAS API is recommended.  If your team is stronger writing direct database queries then using the sender and receiver clients that connect to the IAS API on your behalf may be your preference.  

This wiki is set up to guide you through which pages you should read in order to develop your integration solution.  As part of the IAS onboarding process and as you begin development, the IAS technical team can be engaged for additional guidance and to answer any technical questions as needed. Please reach out to OCAS' Customer Success team if you would like technical assistance.

### Comparison of the Integration Approaches ###

| | IAS API | Sender/Receiver Clients 
| --- | --- | --- |
| Experience with Consuming an API | Required | Not Required 
| Experience with databases and query languages (PL/SQL or T/SQL) | Not Required | Required
| Frequency of synchronization | Near Real-Time | Scheduled/batch processing 
| Exchanging Program Catalogue Data | Supported | Not Supported

### Will you communicate directly with the IAS API? ###

* If **yes**, then please continue with [Getting Started using the IAS API](Getting-Started-with-the-IAS-API)
* If **no**, then continue with [Getting Started using the Sender/Receiver Clients](Getting-Started-with-Clients)
