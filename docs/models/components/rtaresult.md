# RTAResult

The decision made on a card authorization.

## Example Usage

```typescript
import { RTAResult } from "@moovio/sdk/models/components";

let value: RTAResult = "partially-approved";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"approved" | "partially-approved" | "declined" | Unrecognized<string>
```