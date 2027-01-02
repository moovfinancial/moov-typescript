# RTAExpiry

Details of an authorization hold expiring.

## Example Usage

```typescript
import { RTAExpiry } from "@moovio/sdk/models/components";

let value: RTAExpiry = {
  source: "network",
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `source`                                                                 | [components.RTAExpirySource](../../models/components/rtaexpirysource.md) | :heavy_check_mark:                                                       | Identifies who expired an authorization hold.                            |