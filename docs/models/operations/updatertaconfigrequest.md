# UpdateRTAConfigRequest

## Example Usage

```typescript
import { UpdateRTAConfigRequest } from "@moovio/sdk/models/operations";

let value: UpdateRTAConfigRequest = {
  accountID: "<id>",
  updateRTAConfig: {},
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `accountID`                                                              | *string*                                                                 | :heavy_check_mark:                                                       | The Moov account that receives real-time authorization (RTA) messages.   |
| `updateRTAConfig`                                                        | [components.UpdateRTAConfig](../../models/components/updatertaconfig.md) | :heavy_check_mark:                                                       | N/A                                                                      |