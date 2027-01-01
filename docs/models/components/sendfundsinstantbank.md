# SendFundsInstantBank

Underwriting data for the `send-funds.instant-bank` capability.

## Example Usage

```typescript
import { SendFundsInstantBank } from "@moovio/sdk/models/components";

let value: SendFundsInstantBank = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `estimatedActivity`                                                             | [components.EstimatedActivity](../../models/components/estimatedactivity.md)    | :heavy_minus_sign:                                                              | Estimated transaction activity for sending funds through instant bank payments. |