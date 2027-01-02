# RTAMetadata

Key-value pairs the integrator has stored on each resource involved in the authorization.

## Example Usage

```typescript
import { RTAMetadata } from "@moovio/sdk/models/components";

let value: RTAMetadata = {};
```

## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `account`                           | Record<string, *string*>            | :heavy_minus_sign:                  | Metadata stored on the account.     |
| `card`                              | Record<string, *string*>            | :heavy_minus_sign:                  | Metadata stored on the card.        |
| `cardholder`                        | Record<string, *string*>            | :heavy_minus_sign:                  | Metadata stored on the cardholder.  |
| `transaction`                       | Record<string, *string*>            | :heavy_minus_sign:                  | Metadata stored on the transaction. |