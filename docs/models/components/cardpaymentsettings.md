# CardPaymentSettings

User provided settings to manage card payments. This data is only allowed on a business account.

## Example Usage

```typescript
import { CardPaymentSettings } from "@moovio/sdk/models/components";

let value: CardPaymentSettings = {
  statementDescriptor: "Whole Body Fitness",
};
```

## Fields

| Field                                                                                                                                                                                                | Type                                                                                                                                                                                                 | Required                                                                                                                                                                                             | Description                                                                                                                                                                                          | Example                                                                                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `statementDescriptor`                                                                                                                                                                                | *string*                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                   | The description that shows up on credit card transactions. This will default to the account's display name on account creation. If `displayName` is longer than 22 characters, it will be truncated. | Whole Body Fitness                                                                                                                                                                                   |