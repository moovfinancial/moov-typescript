# RTASigningSecretStatus

Where a signing secret is in its rotation.

## Example Usage

```typescript
import { RTASigningSecretStatus } from "@moovio/sdk/models/components";

let value: RTASigningSecretStatus = "primary";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"primary" | "secondary" | "retired" | Unrecognized<string>
```