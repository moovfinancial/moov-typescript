# CreateRTASigningSecretRequest

## Example Usage

```typescript
import { CreateRTASigningSecretRequest } from "@moovio/sdk/models/operations";

let value: CreateRTASigningSecretRequest = {
  accountID: "<id>",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |