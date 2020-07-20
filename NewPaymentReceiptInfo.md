### `NewPaymentReceiptInfo` Data model ###

| Property    | Type                                                                          |
| ----------- | ----------------------------------------------------------------------------- |
| receiptType | _string_ ([ReceiptType Lookup](receipttype))                                             |
| paymentDate | _string_ date string in format `yyyy-MM-dd`                                   |
| amount      | _number_ (min 0.00, max 999,999,999.00)                                       |
| number      | _[nullable] string_ the receipt number, invoice number, or college identifier |

**_Example:_**

```JSON
{
  "receiptType": "Deposit",
  "paymentDate": "2018-04-20",
  "amount": 2000.00,
  "number": "INV54321"
}
```

***

[Back to Event Data Model list](Data-Models)