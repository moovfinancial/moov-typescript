# UpdateSweepConfigResponse

## Example Usage

```typescript
import { UpdateSweepConfigResponse } from "@moovio/sdk/models/operations";

let value: UpdateSweepConfigResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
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
    createdOn: new Date("2027-09-17T11:40:34.402Z"),
    updatedOn: new Date("2025-10-08T08:58:50.735Z"),
  },
};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `headers`                                                        | Record<string, *string*[]>                                       | :heavy_check_mark:                                               | N/A                                                              |
| `result`                                                         | [components.SweepConfig](../../models/components/sweepconfig.md) | :heavy_check_mark:                                               | N/A                                                              |