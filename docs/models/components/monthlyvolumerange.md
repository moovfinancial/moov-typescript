# MonthlyVolumeRange

  The expected total dollar amount of transactions a business will process in a typical month, expressed as a range in US dollars.
  
  Each range includes its lower bound and excludes its upper bound. For example, `10k-50k` covers monthly volume of at least $10,000 and less than $50,000.

## Example Usage

```typescript
import { MonthlyVolumeRange } from "@moovio/sdk/models/components";

let value: MonthlyVolumeRange = "100k-250k";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"under-10k" | "10k-50k" | "50k-100k" | "100k-250k" | "250k-500k" | "500k-1m" | "1m-5m" | "over-5m" | Unrecognized<string>
```