# InitiateRefundResponseResult


## Supported Types

### `components.CreateRefundResponse`

```typescript
const value: components.CreateRefundResponse = {
  refundID: "<id>",
  createdOn: new Date("2025-08-18T20:26:58.911Z"),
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

