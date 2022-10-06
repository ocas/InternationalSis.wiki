### `Address` Data model ###

| Property   | Type                                                                 |
| ---------- | -------------------------------------------------------------------- |
| street     | _string_ (min 1, max 100)                                             |
| apartment  | _[nullable] string_ (min 1, max 40)                                  |
| city       | _string_ (min 1, max 30)                                             |
| province   | _[nullable] string_ ISO3166-2 [see Country and Provinces Lookup](country-and-provinces)  |
| country    | _string_ ISO3166-1 alpha-2 [see Country and Provinces Lookup](country-and-provinces)     |
| postalCode | _string_ (min 1, max 17)                                             |

**_Notes:_**

The mailing address for the applicant is required. In the UI, there is a question "_Is the applicant's current address the same as the applicant's mailing address?_"
* If Yes is selected, then no additional information is required. Wherever current address fields are used in reports or other places in IAS, (such as Country of Residency) these values will be inherited from the mailing address.
* If No is selected, then the applicant must also provide their current address. When current address fields are provided, these values will be used as the data source for Current Country of Residency wherever this is used in IAS.

**_Example:_**

```JSON
{
  "street": "131 Gottlieb Squares",
  "apartment": "2148",
  "city": "Johnton",
  "province": null,
  "country": "YE",
  "postalCode": "35625-6412"
}
```

***

[Back to Event Data Model list](Data-Models)