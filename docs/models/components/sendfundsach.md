# SendFundsAch

Underwriting data for the `send-funds.ach` capability.

## Example Usage

```typescript
import { SendFundsAch } from "@moovio/sdk/models/components";

let value: SendFundsAch = {};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `estimatedActivity`                                                          | [components.EstimatedActivity](../../models/components/estimatedactivity.md) | :heavy_minus_sign:                                                           | Estimated transaction activity for sending funds through ACH.                |