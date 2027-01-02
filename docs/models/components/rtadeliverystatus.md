# RTADeliveryStatus

The delivery status of a real-time authorization (RTA) message.

## Example Usage

```typescript
import { RTADeliveryStatus } from "@moovio/sdk/models/components";

let value: RTADeliveryStatus = "pending";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "delivered" | "failed" | Unrecognized<string>
```