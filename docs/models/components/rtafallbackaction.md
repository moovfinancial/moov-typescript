# RTAFallbackAction

The result Moov sends to the card network when a fallback applies.

## Example Usage

```typescript
import { RTAFallbackAction } from "@moovio/sdk/models/components";

let value: RTAFallbackAction = "decline";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"use-preliminary" | "decline" | Unrecognized<string>
```