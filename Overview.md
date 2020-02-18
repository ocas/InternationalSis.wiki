# SIS Integration Fundamentals 

The SIS Integration capabilities of IAS respects the fact that each college handles international applicants differently and can have significantly different processes even from their own domestic applicants process.  Ultimately, each student be it domestic or international needs to end up in the college’s student information system.  How and when that happens is entirely up to the college. 

The SIS Integration tools are also platform agnostic and offer a means to get international applicant data to the college but they do not directly connect to your SIS product (be it Ellucian Banner, Oracle PeopleSoft or custom).  This “last mile” of taking event data and loading it in your SIS’ data tables will be work for the College’s IT team.  OCAS will fully support the tools provided in the SIS integration toolkit  as well as helping the college understand the IAS event models, however OCAS does not claim to be experts in the SIS system used at your college or how it is integrated into your colleges international admissions processes. 

Integration can have two principle approaches; one-way or two-way.   

## One-Way Integration  

One-way offers a simple way of getting IAS data into the college SIS.  All international admissions processes occur within the IAS College Portal 

![One-way integration](https://github.com/ocas/InternationalSis/raw/master/assets/one-way-integration.png)

## Two-Way Integration 

Two-way enables the college to manage much or all the admissions processes in their SIS.  Application data from IAS is sent to the college as changes are made, and admissions data is sent back to IAS from the college as changes are made in the SIS.  Generally, two-way integration is done in place of managing admissions decisions in the IAS (college can only make admissions decisions in one place or the other) 

![Two-way integration](https://github.com/ocas/InternationalSis/raw/master/assets/two-way-integration.png)