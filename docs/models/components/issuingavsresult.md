# IssuingAVSResult

The result of Moov's address verification (AVS) check.

## Example Usage

```typescript
import { IssuingAVSResult } from "@moovio/sdk/models/components";

let value: IssuingAVSResult = "unavailable";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"full-match" | "address-match-only" | "postal-match-only" | "no-match" | "not-requested" | "unavailable" | "not-checked" | Unrecognized<string>
```