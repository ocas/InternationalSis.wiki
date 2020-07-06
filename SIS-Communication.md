The OCAS IAS SIS Solution is a modern, event-based messaging solution.  Receiving data from the OCAS IAS solution is very different than the OCAS Coltrane Domestic solution and does not conform to the Coltrane flat-file or record type solution for domestic. 

| | Domestic (Coltrane)	| International |
| - | -------- | ------------- |
| Receive/Send Frequency | Once a Day (24hr) | Near real time (~1min) |
| Reconcile Frequency | Once a Day (24hr) | Colleges Discretion |
| Persistence | Flat File | Relational DB Table |
| Content Format | XML (was custom) | JSON (xml optional) |
| Behavior | Transactional in nature (24 hr.) | Event driven design (replay) |
| Transmission | SFTP (flat files) | HTTPS (through OCAS Clients) |

Each event represents a change in application state within IAS that the college may be interested in reflecting in their SIS.  It is not required for a college to consume each type of event, in all circumstances.  For example, depending on the college’s processes, the Application Update event may only be ingested into the SIS.  A single SIS event can only be one way:  inbound to the college or outbound from the college.

An **Inbound Event** is information from the OCAS IAS being sent to the College’s SIS.

An **Outbound Event** is information from the College’s SIS being sent to the OCAS IAS.

An event triggered in IAS is based on a change in application data and will be available for the college to consume if the college is configured to receive that event type.  While the event itself describes the changes made, the data inside the event will not contain the full record details of the record that changed.

When implementing SIS Integration it is important to consider order of processing of Inbound and Outbound events.  It is not advisable to have different schedules for consumption of inbound events and transmission of outbound events.  For each execution of the sync, the college should retrieve/consume/process all pending inbound events, followed by sending any pending outbound messages.  This eliminates the chances of state-mismatch of data, particularly for admissions decisions.

## College, Applicant Decisions, Process States and related Event Flow ##

![SIS Event Model](https://github.com/ocas/InternationalSis/raw/master/assets/sis-event-model.png)