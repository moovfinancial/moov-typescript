# RTAReversalType

Indicates whether a reversal undoes all or part of an authorization.

## Example Usage

```typescript
import { RTAReversalType } from "@moovio/sdk/models/components";

let value: RTAReversalType = "full";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"full" | "partial" | Unrecognized<string>
```