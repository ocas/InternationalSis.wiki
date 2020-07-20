### `SisInboundEvent` Data model ###

| Property  | Type                  | Comment                                                            |
| --------- | --------------------- | ------------------------------------------------------------------ |
| id        | _number_              | unique number, should always be processed from smallest to largest |
| eventInfo | _string_ see: [SisEvent](sis-event) |                                                                    |

```JSON
{
  "id": 0,
  "eventInfo": { }
}
```

***

[Back to Event Data Model list](Data-Models)