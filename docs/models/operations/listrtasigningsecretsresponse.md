# ListRTASigningSecretsResponse

## Example Usage

```typescript
import { ListRTASigningSecretsResponse } from "@moovio/sdk/models/operations";

let value: ListRTASigningSecretsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: [],
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `headers`                                                                    | Record<string, *string*[]>                                                   | :heavy_check_mark:                                                           | N/A                                                                          |
| `result`                                                                     | [components.RTASigningSecret](../../models/components/rtasigningsecret.md)[] | :heavy_check_mark:                                                           | N/A                                                                          |