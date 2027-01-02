# RTAAmounts

The amounts involved in an authorization. An amount is omitted when it does not apply.

## Example Usage

```typescript
import { RTAAmounts } from "@moovio/sdk/models/components";

let value: RTAAmounts = {
  requested: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  transaction: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  billing: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  settlement: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  fees: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  cashback: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
  cumulative: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `requested`                                                           | [components.AmountDecimal](../../models/components/amountdecimal.md)  | :heavy_minus_sign:                                                    | The currency-converted transaction amount to decide on.               |
| `transaction`                                                         | [components.AmountDecimal](../../models/components/amountdecimal.md)  | :heavy_minus_sign:                                                    | The amount in the currency the merchant submitted the transaction in. |
| `billing`                                                             | [components.AmountDecimal](../../models/components/amountdecimal.md)  | :heavy_minus_sign:                                                    | The amount in the currency the cardholder is billed in.               |
| `settlement`                                                          | [components.AmountDecimal](../../models/components/amountdecimal.md)  | :heavy_minus_sign:                                                    | The amount in the currency the transaction settles in.                |
| `fees`                                                                | [components.AmountDecimal](../../models/components/amountdecimal.md)  | :heavy_minus_sign:                                                    | Fees charged on the transaction.                                      |
| `cashback`                                                            | [components.AmountDecimal](../../models/components/amountdecimal.md)  | :heavy_minus_sign:                                                    | The cashback amount.                                                  |
| `cumulative`                                                          | [components.AmountDecimal](../../models/components/amountdecimal.md)  | :heavy_minus_sign:                                                    | The running total of amounts for the authorization so far.            |