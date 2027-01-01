# CollectFunds

Underwriting data for the collect-funds capabilities, grouped by payment method.

## Example Usage

```typescript
import { CollectFunds } from "@moovio/sdk/models/components";

let value: CollectFunds = {};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ach`                                                                                      | [components.CollectFundsAch](../../models/components/collectfundsach.md)                   | :heavy_minus_sign:                                                                         | Underwriting data for the `collect-funds.ach` capability.                                  |
| `cardPayments`                                                                             | [components.CollectFundsCardPayments](../../models/components/collectfundscardpayments.md) | :heavy_minus_sign:                                                                         | Underwriting data for the `collect-funds.card-payments` capability.                        |