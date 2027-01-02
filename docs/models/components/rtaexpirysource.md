# RTAExpirySource

Identifies who expired an authorization hold.

## Example Usage

```typescript
import { RTAExpirySource } from "@moovio/sdk/models/components";

let value: RTAExpirySource = "network";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"platform" | "network" | Unrecognized<string>
```