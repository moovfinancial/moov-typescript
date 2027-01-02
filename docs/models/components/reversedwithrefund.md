# ReversedWithRefund

## Example Usage

```typescript
import { ReversedWithRefund } from "@moovio/sdk/models/components";

let value: ReversedWithRefund = {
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

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `refund`                                                                         | [components.CardAcquiringRefund](../../models/components/cardacquiringrefund.md) | :heavy_check_mark:                                                               | Details of a card refund.                                                        |