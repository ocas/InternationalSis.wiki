### `FutureProgram` Data model ###

| Property                | Type                                                                |
| ----------------------- | ------------------------------------------------------------------- |
| programCode             | _string_ (min 1, max 10)                                            |
| programLengthType       | _string_ (min 1, max 50) ([ProgramLengthType Lookup](Programlengthtype)) _[nullable]_ |
| programLength           | _[nullable] decimal(18,1)_                                          |
| startDate               | _string_ date string in format `yyyy-MM-dd` _[nullable]_            |
| expectedEndDate         | _string_ date string in format `yyyy-MM-dd` _[nullable]_            |
| firstPaymentAmount      | _[nullable] decimal(18,1)_                                          |
| firstPaymentDate        | _string_ date string in format `yyyy-MM-dd` _[nullable]_            |
| tuitionFee              | _[nullable] decimal(18,1)_                                          |
| internshipType          | _string_ (min 1, max 50) ([InternshipType Lookup](internshiptype)) _[nullable]_    |
| internshipDescription   | _string_ (min 1, max 100) _[nullable]_                              |
| internshipLength        | _[nullable] decimal(18,1)_                                          |
| conditions              | Array[0..5] of [OfferCondition](offercondition)                     |

**_Example:_**

```JSON
{
  "programCode": "X1423",
  "programLengthType": "yearsonly",
  "programLength": "1",
  "startDate": "2019-01-01",
  "expectedEndDate": "2018-05-01",
  "firstPaymentAmount": "50",
  "firstPaymentDate": "2019-02-01",
  "tuitionFee": "50",
  "internshipType": "notavailable",
  "internshipDescription": "",
  "internshipLength": "5",
  "conditions": [],
}
```

**_Notes:_**

**programLength** and **programLengthType** are related. So you must provide both together, or neither.
Providing one or the other will not work and an appropriate error will be returned.

***

[Back to Event Data Model list](Data-Models)