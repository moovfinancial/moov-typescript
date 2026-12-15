# CreateRTAFallback

Fallback settings for a new configuration. Unset settings use Moov's defaults.

## Example Usage

```typescript
import { CreateRTAFallback } from "@moovio/sdk/models/components";

let value: CreateRTAFallback = {};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `timeout`                                                                    | [components.RTAFallbackAction](../../models/components/rtafallbackaction.md) | :heavy_minus_sign:                                                           | The result Moov sends to the card network when a fallback applies.           |
| `invalid`                                                                    | [components.RTAFallbackAction](../../models/components/rtafallbackaction.md) | :heavy_minus_sign:                                                           | The result Moov sends to the card network when a fallback applies.           |