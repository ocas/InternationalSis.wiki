| Property            | Type                                                                                                                         |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| applicationNumber   | _string_ (min 1, max 20)                                                                                                     |
| campusCode          | _string_ (min 1, max 4)  _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| deliveryOption      | _string_ ([Lookup](intakedeliveryoption)) _[nullable]_ if intakeId or intakeSisIdentifier is provided                       |
| programCode         | _string_ (min 1, max 10) _[nullable]_ if intakeId or intakeSisIdentifier is provided                                         |
| startDate           | _string_ date string in format `yyyy-MM-dd` _[nullable]_ if intakeId or intakeSisIdentifier is provided                      |
| intakeId            | _[nullable] string_ guid if provided, then intakeSisIdentifier-campusCode-deliveryOption-programCode-startDate must be null  |
| intakeSisIdentifier | _[nullable] string_ (min 1, max 100) if provided, then intakeId-campusCode-deliveryOption-programCode-startDate must be null |
| revokeType          | _string_ ([Lookup](offerrevoketype))                                                                                        |
| otherReason         | _[nullable] string_ (min 1, max 100)                                                                                         |

**_Example:_**

```JSON
{
  "applicationNumber" : "X12345",
  "campusCode" : "main",
  "deliveryOption" : "fulltime",
  "programCode" : "TSTAD1",
  "startDate" : "2018-01-20",
  "intakeId" : null,
  "intakeSisIdentifier" : null,
  "revokeType" : "other",
  "otherReason" : "something that isn't covered in the list of common responses"
}
```