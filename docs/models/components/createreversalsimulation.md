# CreateReversalSimulation

## Example Usage

```typescript
import { CreateReversalSimulation } from "@moovio/sdk/models/components";

let value: CreateReversalSimulation = {
  amount: "-14.89",
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           | Example                                                               |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `amount`                                                              | *string*                                                              | :heavy_minus_sign:                                                    | The amount to reverse. Omit it to reverse the full authorized amount. | -14.89                                                                |