# ListRTADeliveryStatesResponse

## Example Usage

```typescript
import { ListRTADeliveryStatesResponse } from "@moovio/sdk/models/operations";

let value: ListRTADeliveryStatesResponse = {
  headers: {},
  result: [
    {
      endpointKind: "notification",
      status: "paused",
      consecutiveFailures: 727243,
    },
  ],
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `headers`                                                                    | Record<string, *string*[]>                                                   | :heavy_check_mark:                                                           | N/A                                                                          |
| `result`                                                                     | [components.RTADeliveryState](../../models/components/rtadeliverystate.md)[] | :heavy_check_mark:                                                           | N/A                                                                          |