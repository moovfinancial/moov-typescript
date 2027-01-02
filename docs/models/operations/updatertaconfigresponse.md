# UpdateRTAConfigResponse

## Example Usage

```typescript
import { UpdateRTAConfigResponse } from "@moovio/sdk/models/operations";

let value: UpdateRTAConfigResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    notificationsEnabled: false,
    notificationURL: "https://livid-outlaw.net",
    decisionsEnabled: false,
    responseDeadlineMs: 896977,
    fallback: {
      timeout: "use-preliminary",
      invalid: "use-preliminary",
    },
    ledgerType: "external",
    createdOn: new Date("2026-02-01T15:46:14.402Z"),
    updatedOn: new Date("2027-07-14T14:13:48.592Z"),
  },
};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `headers`                                                    | Record<string, *string*[]>                                   | :heavy_check_mark:                                           | N/A                                                          |
| `result`                                                     | [components.RTAConfig](../../models/components/rtaconfig.md) | :heavy_check_mark:                                           | N/A                                                          |