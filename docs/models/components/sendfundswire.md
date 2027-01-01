# SendFundsWire

Underwriting data for the `send-funds.wire` capability.

## Example Usage

```typescript
import { SendFundsWire } from "@moovio/sdk/models/components";

let value: SendFundsWire = {};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `estimatedActivity`                                                          | [components.EstimatedActivity](../../models/components/estimatedactivity.md) | :heavy_minus_sign:                                                           | Estimated transaction activity for sending funds by wire.                    |