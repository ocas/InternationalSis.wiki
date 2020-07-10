### `ApplicantCollegeDetails` Data model ###

| Property  | Type                                |
| --------- | ----------------------------------- |
| number    | _string_ _required_ (min 1, max 20) the Applicant Number (not Application Number) |
| studentId | _string_ (min 0, max 30)            |

**_Example:_**

#### ApplicantCollegeDetails JSON ####

```JSON
{
  "number": "X12345",
  "studentId": "SID-1234"
}
```

#### ApplicantCollegeDetails XML ####
_For Sender/Receiver Clients Only_

```XML
<root>
  <number>X12345</number>
  <studentId>SID-1234</studentId>
</root>
```

***

[Back to Event Data Model list](Data-Models)