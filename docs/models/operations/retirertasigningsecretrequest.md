# RetireRTASigningSecretRequest

## Example Usage

```typescript
import { RetireRTASigningSecretRequest } from "@moovio/sdk/models/operations";

let value: RetireRTASigningSecretRequest = {
  accountID: "<id>",
  signingSecretID: "<id>",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `signingSecretID`                                                      | *string*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |