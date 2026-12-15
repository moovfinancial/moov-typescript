# CreateRTASigningSecretResponse

## Example Usage

```typescript
import { CreateRTASigningSecretResponse } from "@moovio/sdk/models/operations";

let value: CreateRTASigningSecretResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [],
  },
  result: {
    signingSecretID: "<id>",
    status: "secondary",
    createdOn: new Date("2024-08-12T14:29:51.191Z"),
    secret: "<value>",
  },
};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `headers`                                                                                | Record<string, *string*[]>                                                               | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `result`                                                                                 | [components.CreatedRTASigningSecret](../../models/components/createdrtasigningsecret.md) | :heavy_check_mark:                                                                       | N/A                                                                                      |