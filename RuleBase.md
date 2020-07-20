### `RuleBase` Data model ###

| Property     | Type                       |
| ------------ | -------------------------- |
| applicableTo | [RuleApplicableTo Lookup](ruleapplicableto) |
| items        | Array[0..*] of _string_    |

**_Example:_**

```JSON
{
    "applicableTo": "Only",
    "items": [
        "SIS Identifier"
    ]
}
```

***

[Back to Event Data Model list](Data-Models)
