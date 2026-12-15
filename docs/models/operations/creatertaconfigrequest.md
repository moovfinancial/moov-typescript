# CreateRTAConfigRequest

## Example Usage

```typescript
import { CreateRTAConfigRequest } from "@moovio/sdk/models/operations";

let value: CreateRTAConfigRequest = {
  accountID: "<id>",
  createRTAConfig: {
    notificationURL: "https://finished-bug.biz",
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `accountID`                                                              | *string*                                                                 | :heavy_check_mark:                                                       | The Moov account that receives real-time authorization (RTA) messages.   |
| `createRTAConfig`                                                        | [components.CreateRTAConfig](../../models/components/creatertaconfig.md) | :heavy_check_mark:                                                       | N/A                                                                      |