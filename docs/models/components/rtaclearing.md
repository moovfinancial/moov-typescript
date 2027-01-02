# RTAClearing

Details of a clearing.

## Example Usage

```typescript
import { RTAClearing } from "@moovio/sdk/models/components";

let value: RTAClearing = {
  originalAuthorizationAmount: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  remainingHoldAmount: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `captureSequence`                                                                       | *number*                                                                                | :heavy_minus_sign:                                                                      | The position of this clearing among the clearings for the authorization, starting at 1. |
| `isFinalCapture`                                                                        | *boolean*                                                                               | :heavy_minus_sign:                                                                      | Whether this is the last clearing for the authorization.                                |
| `originalAuthorizationAmount`                                                           | [components.AmountDecimal](../../models/components/amountdecimal.md)                    | :heavy_minus_sign:                                                                      | The amount of the original authorization.                                               |
| `remainingHoldAmount`                                                                   | [components.AmountDecimal](../../models/components/amountdecimal.md)                    | :heavy_minus_sign:                                                                      | The amount still held on the authorization after this clearing.                         |