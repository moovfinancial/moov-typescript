# CollectFundsAch

Underwriting data for the `collect-funds.ach` capability.

## Example Usage

```typescript
import { CollectFundsAch } from "@moovio/sdk/models/components";

let value: CollectFundsAch = {};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `estimatedActivity`                                                          | [components.EstimatedActivity](../../models/components/estimatedactivity.md) | :heavy_minus_sign:                                                           | Estimated transaction activity for collecting funds through ACH.             |