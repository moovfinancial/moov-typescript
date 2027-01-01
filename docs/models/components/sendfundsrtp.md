# SendFundsRtp

Underwriting data for the `send-funds.rtp` capability.

## Example Usage

```typescript
import { SendFundsRtp } from "@moovio/sdk/models/components";

let value: SendFundsRtp = {};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `estimatedActivity`                                                          | [components.EstimatedActivity](../../models/components/estimatedactivity.md) | :heavy_minus_sign:                                                           | Estimated transaction activity for sending funds through RTP.                |