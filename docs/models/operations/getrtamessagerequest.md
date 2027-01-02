# GetRTAMessageRequest

## Example Usage

```typescript
import { GetRTAMessageRequest } from "@moovio/sdk/models/operations";

let value: GetRTAMessageRequest = {
  accountID: "<id>",
  messageID: "<id>",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `messageID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The ID of the message.                                                 |