# SendFundsPushToCard

Underwriting data for the `send-funds.push-to-card` capability.

## Example Usage

```typescript
import { SendFundsPushToCard } from "@moovio/sdk/models/components";

let value: SendFundsPushToCard = {};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `estimatedActivity`                                                              | [components.EstimatedActivity](../../models/components/estimatedactivity.md)     | :heavy_minus_sign:                                                               | Estimated transaction activity for sending funds through push-to-card transfers. |