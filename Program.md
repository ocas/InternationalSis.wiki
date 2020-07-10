### `Program` Data model ###

| Property                 | Type                                           |
| ------------------------ | ---------------------------------------------- |
| code                     | _string_ (min 1, max 10)                       |
| title                    | _string_ (min 1, max 255)                      |
| credential               | _string_ ([Lookup](programcredentialtype))     |
| internationalProgramType | _string_ ([Lookup](internationalprogramtype))  |

**_Example:_**

```JSON
{
  "code": "X1423",
  "title": "Some Test Program",
  "credential": "diploma",
  "internationalProgramType": "Normal"
}
```

***

[Back to Event Data Model list](Data-Models)