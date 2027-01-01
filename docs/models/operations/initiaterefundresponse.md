# InitiateRefundResponse

## Example Usage

```typescript
import { InitiateRefundResponse } from "@moovio/sdk/models/operations";

let value: InitiateRefundResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    refundID: "<id>",
    createdOn: new Date("2026-04-12T14:34:53.332Z"),
    updatedOn: new Date("2027-11-18T22:51:22.581Z"),
    status: "failed",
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

| Field                                     | Type                                      | Required                                  | Description                               |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| `headers`                                 | Record<string, *string*[]>                | :heavy_check_mark:                        | N/A                                       |
| `result`                                  | *operations.InitiateRefundResponseResult* | :heavy_check_mark:                        | N/A                                       |