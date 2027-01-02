# RTATransactionType

Indicates whether the transaction is a purchase or a refund.

## Example Usage

```typescript
import { RTATransactionType } from "@moovio/sdk/models/components";

let value: RTATransactionType = "refund";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"purchase" | "refund" | Unrecognized<string>
```