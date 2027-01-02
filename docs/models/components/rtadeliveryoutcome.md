# RTADeliveryOutcome

The result of a delivery attempt.

## Example Usage

```typescript
import { RTADeliveryOutcome } from "@moovio/sdk/models/components";

let value: RTADeliveryOutcome = "timeout";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"delivered" | "throttled" | "setup-error" | "rejected" | "server-error" | "timeout" | "tls-error" | "connection-error" | Unrecognized<string>
```