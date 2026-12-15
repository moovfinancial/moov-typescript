# NetworkIdentifierProgram

The card program for a network identifier. `card-present` is returned when a separate enabled card-present assignment exists; once consolidated into a single acquiring assignment, only `acquiring` is returned.

## Example Usage

```typescript
import { NetworkIdentifierProgram } from "@moovio/sdk/models/components";

let value: NetworkIdentifierProgram = "acquiring";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"acquiring" | "push" | "pull" | "card-present" | Unrecognized<string>
```