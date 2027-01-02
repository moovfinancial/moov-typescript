# Reversal

Contains either a cancellation or refund, depending on the method used to reverse the transfer.


## Supported Types

### `components.ReversedWithCancellation`

```typescript
const value: components.ReversedWithCancellation = {
  cancellation: {
    cancellationID: "<id>",
    status: "failed",
    createdOn: new Date("2027-04-14T11:05:16.598Z"),
  },
};
```

### `components.ReversedWithRefund`

```typescript
const value: components.ReversedWithRefund = {
  refund: {
    refundID: "<id>",
    createdOn: new Date("2025-03-30T02:14:06.504Z"),
    updatedOn: new Date("2026-03-06T01:04:37.808Z"),
    status: "created",
    amount: {
      currency: "USD",
      valueDecimal: "12.987654321",
    },
    amountDetails: {
      surcharge: {
        currency: "USD",
        valueDecimal: "12.987654321",
      },
    },
    processingDetails: {},
  },
};
```

