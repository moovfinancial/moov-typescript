# CreateRefundResponse


## Supported Types

### `components.CardAcquiringRefund`

```typescript
const value: components.CardAcquiringRefund = {
  refundID: "<id>",
  createdOn: new Date("2027-06-08T01:28:19.405Z"),
  updatedOn: new Date("2025-10-26T02:58:28.975Z"),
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
};
```

### `components.AsyncCreatedRefund`

```typescript
const value: components.AsyncCreatedRefund = {
  refundID: "<id>",
  createdOn: new Date("2027-11-13T02:36:28.617Z"),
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
};
```

