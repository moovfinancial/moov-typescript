# RTAReversal

Details of an authorization reversal.

## Example Usage

```typescript
import { RTAReversal } from "@moovio/sdk/models/components";

let value: RTAReversal = {
  type: "full",
  amount: {
    currency: "USD",
    valueDecimal: "12.987654321",
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `type`                                                                   | [components.RTAReversalType](../../models/components/rtareversaltype.md) | :heavy_check_mark:                                                       | Indicates whether a reversal undoes all or part of an authorization.     |
| `amount`                                                                 | [components.AmountDecimal](../../models/components/amountdecimal.md)     | :heavy_minus_sign:                                                       | The amount reversed.                                                     |