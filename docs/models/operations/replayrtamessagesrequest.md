# ReplayRTAMessagesRequest

## Example Usage

```typescript
import { ReplayRTAMessagesRequest } from "@moovio/sdk/models/operations";

let value: ReplayRTAMessagesRequest = {
  accountID: "<id>",
  rtaReplay: {},
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `rtaReplay`                                                            | [components.RTAReplay](../../models/components/rtareplay.md)           | :heavy_check_mark:                                                     | N/A                                                                    |