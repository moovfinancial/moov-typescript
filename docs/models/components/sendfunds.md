# SendFunds

Underwriting data for the send-funds capabilities, grouped by payment method.

## Example Usage

```typescript
import { SendFunds } from "@moovio/sdk/models/components";

let value: SendFunds = {};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ach`                                                                              | [components.SendFundsAch](../../models/components/sendfundsach.md)                 | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.ach` capability.                             |
| `pushToCard`                                                                       | [components.SendFundsPushToCard](../../models/components/sendfundspushtocard.md)   | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.push-to-card` capability.                    |
| `rtp`                                                                              | [components.SendFundsRtp](../../models/components/sendfundsrtp.md)                 | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.rtp` capability.                             |
| `instantBank`                                                                      | [components.SendFundsInstantBank](../../models/components/sendfundsinstantbank.md) | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.instant-bank` capability.                    |
| `wire`                                                                             | [components.SendFundsWire](../../models/components/sendfundswire.md)               | :heavy_minus_sign:                                                                 | Underwriting data for the `send-funds.wire` capability.                            |