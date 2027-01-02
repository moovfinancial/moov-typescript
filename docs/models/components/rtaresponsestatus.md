# RTAResponseStatus

Identifies what happened to the integrator's response to a request for an authorization decision.

## Example Usage

```typescript
import { RTAResponseStatus } from "@moovio/sdk/models/components";

let value: RTAResponseStatus = "invalid";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"received" | "late" | "timeout" | "invalid" | "not-requested" | Unrecognized<string>
```