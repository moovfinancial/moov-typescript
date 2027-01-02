# RTAMessageType

Identifies the kind of real-time authorization (RTA) message, which determines how to interpret the rest of the message.

## Example Usage

```typescript
import { RTAMessageType } from "@moovio/sdk/models/components";

let value: RTAMessageType = "authorization-advice";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"authorization-request" | "authorization-outcome" | "authorization-advice" | "authorization-reversal" | "authorization-expired" | "clearing" | "clearing-force-post" | Unrecognized<string>
```