# RTADecidedBy

Identifies who made the decision on a card authorization.

## Example Usage

```typescript
import { RTADecidedBy } from "@moovio/sdk/models/components";

let value: RTADecidedBy = "moov-preliminary";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"integrator" | "moov-preliminary" | "moov-fallback" | "moov-stip" | "moov-hard-check" | Unrecognized<string>
```