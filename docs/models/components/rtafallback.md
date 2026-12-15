# RTAFallback

What Moov does when an authorization request gets no valid decision.

## Example Usage

```typescript
import { RTAFallback } from "@moovio/sdk/models/components";

let value: RTAFallback = {
  timeout: "use-preliminary",
  invalid: "decline",
};
```

## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `timeout`                                                                                                    | [components.RTAFallbackAction](../../models/components/rtafallbackaction.md)                                 | :heavy_check_mark:                                                                                           | Applies when no response arrives before the deadline or Moov cannot reach `decisionURL`.                     |
| `invalid`                                                                                                    | [components.RTAFallbackAction](../../models/components/rtafallbackaction.md)                                 | :heavy_check_mark:                                                                                           | Applies when a response is malformed, has no `decision`, or has an `approve` decision that fails validation. |