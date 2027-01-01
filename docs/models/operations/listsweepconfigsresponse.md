# ListSweepConfigsResponse

## Example Usage

```typescript
import { ListSweepConfigsResponse } from "@moovio/sdk/models/operations";

let value: ListSweepConfigsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: [
    {
      sweepConfigID: "<id>",
      walletID: "<id>",
      status: "disabled",
      pushPaymentMethod: {
        paymentMethodID: "<id>",
      },
      pullPaymentMethod: {
        paymentMethodID: "<id>",
      },
      schedule: {
        cutoffTime: "<value>",
        timezone: "America/New_York",
      },
      createdOn: new Date("2027-03-06T18:02:23.097Z"),
      updatedOn: new Date("2026-01-15T22:09:30.741Z"),
    },
  ],
};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `headers`                                                          | Record<string, *string*[]>                                         | :heavy_check_mark:                                                 | N/A                                                                |
| `result`                                                           | [components.SweepConfig](../../models/components/sweepconfig.md)[] | :heavy_check_mark:                                                 | N/A                                                                |