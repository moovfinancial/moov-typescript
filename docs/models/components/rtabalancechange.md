# RTABalanceChange

Indicates whether the transaction increases or decreases the cardholder's available balance.

## Example Usage

```typescript
import { RTABalanceChange } from "@moovio/sdk/models/components";

let value: RTABalanceChange = "increase";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"increase" | "decrease" | Unrecognized<string>
```